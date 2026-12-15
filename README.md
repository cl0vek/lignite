# Lignite

Structured logging and metrics for Cave programs: levels, records with
ordered typed fields, JSON Lines, logfmt and a coloured console format,
parsers for its own JSON and logfmt, sinks (descriptor, rotating file,
in-memory ring, capture, null) with buffering and per-sink levels, sampling
and rate limits, per-component levels, redaction and size limits, and
counters, gauges and histograms with Prometheus text exposition.

There are no globals in Cave, so there is no global logger: a `Logger` is a
value that the program creates and passes by `&mut`. There is no wall clock
either: records carry the logger's uptime until the program tells the
logger the time once with `set_unix_time`.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:lignite=../lignite/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`lignite::info`). Import the
types you name: `use lignite::Level`, `use lignite::Format`, and
`lignite::Logger`, `lignite::Record` or `lignite::Metrics` for function
parameters. `match` arms on an error need no import.

Lignite uses only Cave's built-in modules (`std`, `fs`, `net` for the
monotonic clock, `proc` for the process id). It is self-contained, and was
developed and tested with `cave 0.1.0-beta.1 (commit d50b35b9f8dd)` on
Linux. `env_get` and `sink_stderr`'s colour check read
`/proc/self/environ`, which is Linux-only; everything else is portable.

## Guide

### Messages and events

```cave
use lignite::Level
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Logfmt))
    lignite::clock_manual(&mut log, 0)          // a fixed clock, for this example

    lignite::info(&mut log, "listening")
    lignite::debug(&mut log, "not shown: the threshold is info")

    let e = lignite::event(&mut log, Level::Warn, "slow request")
    lignite::str(&mut log, e, "path", "/search")
    lignite::int(&mut log, e, "status", 200)
    lignite::duration_ms(&mut log, e, "took", 1520)
    lignite::emit(&mut log, e)
    return 0
}
```

```text
time=+0.000s level=info msg=listening
time=+0.000s level=warn msg="slow request" path=/search status=200 took=1.520s
```

`trace`, `debug`, `info`, `warn`, `error` and `fatal` log a message;
`log(&mut log, level, msg)` takes the level as a value. For fields, `event`
starts a record and returns an `Event`, a small copyable handle to a
scratch record that the logger owns. Add fields with `str`, `text` (bytes),
`int`, `float`, `bool`, `duration_ms`, `elapsed`, `bytes` (shown as hex),
`err` (error text) and `secret`, then `emit` it; `emit` hands the scratch
record back, and the next event reuses its buffers. `cancel` drops an event. An event that is never emitted is
reused later; at most eight can be open at once, after which the oldest
unemitted one is taken back.

When the level is below the threshold, `event` returns an event that is off
(`e.on` is false) and every call on it returns at once. A disabled call
costs under a nanosecond to a few nanoseconds; "Speed" below explains the
difference.

The levels are `Trace`, `Debug`, `Info`, `Warn`, `Error`, `Fatal`, and
`Off`, which is only a threshold. `fatal` flushes every sink but does not
end the program.

### Context and scopes

```cave
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Logfmt))
    lignite::set_timestamps(&mut log, false)
    lignite::with_str(&mut log, "service", "api")

    lignite::scope_named(&mut log, "http")      // a cheap child logger
    lignite::with_int(&mut log, "conn", 7)
    lignite::info(&mut log, "accepted")
    lignite::scope_end(&mut log)                // back to the parent

    lignite::info(&mut log, "idle")
    return 0
}
```

```text
level=info msg=accepted logger=http service=api conn=7
level=info msg=idle service=api
```

`with_str`, `with_text`, `with_int`, `with_bool` and `with_pid` attach
fields to every later record, before the record's own fields.
`scope_begin` remembers the context and the component name and
`scope_end` restores them; `scope_named` also sets the name. An event keeps
the context it started with.

### Formats

```cave
use lignite::Level

fn main() -> i32 {
    var r = lignite::record_new(Level::Error, "write failed\ndisk full")
    lignite::record_set_time(&mut r, 2, 1765704600123)
    lignite::record_set_name(&mut r, &std::bytes_from_str("db"))
    lignite::add_str(&mut r, &std::bytes_from_str("path"), &std::bytes_from_str("/var/x y"))
    lignite::add_int(&mut r, &std::bytes_from_str("errno"), 28)
    lignite::add_float(&mut r, &std::bytes_from_str("used"), 0.97)

    var out: bytes = seq_new()
    lignite::format_json(&r, &mut out)
    push(out, '\n')
    lignite::format_logfmt(&r, &mut out)
    push(out, '\n')
    lignite::format_console(&r, false, &mut out)
    push(out, '\n')
    let t = std::bytes_from_str("[{LEVEL}] {msg} ({fields})")
    lignite::format_template(&r, &t, &mut out)
    push(out, '\n')
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
{"time":"2025-12-14T09:30:00.123Z","level":"error","msg":"write failed\ndisk full","logger":"db","path":"/var/x y","errno":28,"used":0.97}
time=2025-12-14T09:30:00.123Z level=error msg="write failed\ndisk full" logger=db path="/var/x y" errno=28 used=0.97
2025-12-14T09:30:00.123Z ERROR [db] write failed
    disk full path="/var/x y" errno=28 used=0.97
[ERROR] write failed\ndisk full (path="/var/x y" errno=28 used=0.97)
```

Every format is a pure function from a `Record` to bytes, and the exact
rules are listed under "Format rules" below. In short:

- **JSON Lines**: keys in a fixed order (`time`, `level`, `msg`, `logger`,
  then the fields as added); RFC 8259 escaping; ill-formed UTF-8 becomes
  U+FFFD, so every line is valid UTF-8 and valid JSON.
- **logfmt**: `key=value` pairs; a value is quoted only when it must be.
- **Console**: for people. The level is five columns wide, a multi-line
  message continues on indented lines, and control bytes in the message
  are shown as `\xHH` so that a message cannot send escape sequences to
  the terminal. With colour on, the level is coloured, fields are dimmed
  and `err` fields are red.
- **Template**: `{time}`, `{level}`, `{LEVEL}`, `{logger}`, `{msg}`,
  `{fields}`, `{json}`, and `{{` for a brace.

A field whose key repeats an earlier one replaces it (the last one wins).
A field named `time`, `level`, `msg` or `logger` is written as
`fields.time` and so on, so it can never be confused with the record's own.

### Time

```cave
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Logfmt))
    lignite::clock_manual(&mut log, 0)
    lignite::clock_advance(&mut log, 1234)
    lignite::info(&mut log, "uptime stamp")
    lignite::set_unix_time(&mut log, 1765704600000)   // from wherever the program learns it
    lignite::clock_advance(&mut log, 500)
    lignite::info(&mut log, "wall-clock stamp")
    return 0
}
```

```text
time=+1.234s level=info msg="uptime stamp"
time=2025-12-14T09:30:00.500Z level=info msg="wall-clock stamp"
```

The logger reads `net::monotonic_millis()`. Until `set_unix_time`, a record
carries the time since the logger was made (`+1.234s`); afterwards an
RFC 3339 UTC time with milliseconds, advanced by the monotonic clock, so it
never goes backwards. `clock_manual` and `clock_advance` put the clock
under program control for tests and replays; `set_timestamps(&mut log,
false)` leaves the time out. `append_rfc3339` and `parse_rfc3339` convert
times on their own, with Howard Hinnant's civil-date algorithms
(`civil_from_days`, `days_from_civil`). `examples/wallclock` shows one way
to learn the time: asking SQLite, where it is installed.

### Sinks

A logger fans each record out to its sinks, each with its own level and
format. `add_sink` returns the sink's id, used by `sink_stats`,
`set_sink_level` and the ring and capture functions.

| Sink | Made by | What it does |
|---|---|---|
| descriptor | `sink_fd(fd, format)` | Writes to a descriptor the program owns. `sink_stderr()` is a console sink on standard error with colour when it is a terminal. |
| file | `sink_file(path, format, max_size, keep)`, `sink_file_bytes` | Appends to a file, rotating `path` to `path.1`, `path.1` to `path.2` and so on when the next write would pass `max_size` bytes, keeping `keep` old files. |
| ring | `sink_ring(capacity, format)` | Keeps the formatted lines of the last `capacity` records: a flight recorder. `ring_dump_on(&mut s, Level::Error, 2)` writes them to stderr when an error arrives. |
| capture | `sink_capture()` | Keeps every record, for tests: `captured_count`, `captured`, `captured_text`. |
| null | `sink_null()` | Counts records and drops them. |

```cave
use lignite::Level
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Json))
    lignite::set_timestamps(&mut log, false)
    var ring = lignite::sink_ring(2, Format::Logfmt)
    lignite::sink_level(&mut ring, Level::Debug)
    lignite::ring_dump_on(&mut ring, Level::Error, 1)
    let r = lignite::add_sink(&mut log, ring)
    lignite::set_level(&mut log, Level::Debug)
    lignite::set_sink_level(&mut log, 0, Level::Info)

    lignite::debug(&mut log, "step 1")
    lignite::debug(&mut log, "step 2")
    lignite::error(&mut log, "failed")

    let st = lignite::sink_stats(&log, r)
    print(st.records)
    return 0
}
```

```text
{"level":"error","msg":"failed"}
level=debug msg="step 2"
level=error msg=failed
3
```

Descriptor and file sinks write each record at once unless
`sink_buffer(&mut s, size)` gives them a buffer. A buffered sink is
flushed when the buffer reaches `size`, when a record at or above the flush
level arrives (`Warn` by default; `sink_flush_level`), and by `flush` and
`close`. A short write is continued. If the descriptor would block, the
rest stays buffered (`stats.blocked` counts this) and is retried with the
next record or `flush`; while it is blocked at most `sink_pending_limit`
bytes (1 MiB by default) are held, and records beyond that are dropped and
counted in `stats.dropped`. Any other write error is counted in
`stats.write_errors`, the records in the buffer are dropped and counted,
and logging goes on.

**Rotation.** A file sink rotates by size only (there is no wall clock for
daily rotation). A record is never split across files, so a record larger
than `max_size` makes one oversized file; with `keep` 0 the file is removed
and started again. If a rename fails (say the file was deleted under the
logger), the sink counts it in `stats.rotate_errors`, reopens `path` and
keeps writing there, and tries again only after another `max_size` bytes.
If the file cannot be opened at all, each write is a counted error and the
sink tries to open it again at the next write. `close` closes the file;
the sink reopens it if it is used again.

**Fork.** Buffered bytes are copied into a child by `proc::fork`. Call
`lignite::flush(&mut log)` before forking, or the child may write them a
second time.

### Levels per component

```cave
use lignite::Level
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Logfmt))
    lignite::set_timestamps(&mut log, false)
    match lignite::set_levels(&mut log, "warn,db=debug,db.pool=error") {
        Ok(rules) => { print(rules) }
        Err(e) => { return 1 }
    }
    lignite::scope_named(&mut log, "db.query")
    lignite::debug(&mut log, "shown: db.query falls under db")
    lignite::scope_end(&mut log)
    lignite::scope_named(&mut log, "db.pool")
    lignite::warn(&mut log, "hidden: db.pool is error and up")
    lignite::scope_end(&mut log)
    lignite::info(&mut log, "hidden: the default is warn")
    return 0
}
```

```text
2
level=debug msg="shown: db.query falls under db" logger=db.query
```

A spec is a comma-separated list. An item without `=` sets the default
threshold; `name=level` sets the level of the component `name` and of
every component below it (`db` covers `db.pool`), and the longest matching
rule wins. Level names ignore case and include `warning`, `err`, `critical`
and `none`. A bad spec is `Err(BadLevel(offset))` or
`Err(EmptyName(offset))`, and changes nothing. `set_level` changes only the
default; `enabled(&log, level)` asks whether a level would be logged.

### Sampling and rate limits

```cave
use lignite::Level
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Logfmt))
    lignite::set_timestamps(&mut log, false)
    lignite::clock_manual(&mut log, 0)
    for i in 0..5 {
        let e = lignite::event_limited(&mut log, Level::Warn, "disk", 1, 2, "disk almost full")
        lignite::int(&mut log, e, "i", i as i64)
        lignite::emit(&mut log, e)
    }
    lignite::clock_advance(&mut log, 1000)
    let e = lignite::event_limited(&mut log, Level::Warn, "disk", 1, 2, "disk almost full")
    lignite::emit(&mut log, e)
    for i in 0..4 {
        let s = lignite::event_sampled(&mut log, Level::Info, "poll", 3, "poll")
        lignite::emit(&mut log, s)
    }
    let n = lignite::report_suppressed(&mut log, Level::Info)
    return 0
}
```

```text
level=warn msg="disk almost full" i=0
level=warn msg="disk almost full" i=1
level=warn msg="disk almost full" suppressed=3
level=info msg=poll
level=info msg=poll suppressed=2
```

`event_limited` is a token bucket per key: `burst` records at once,
refilled at `per_second`. `event_sampled` lets through the first of every
`every` records with a key. Records held back are counted; the next record
let through carries the count in a `suppressed` field, and
`report_suppressed` emits a `suppressed records` summary for keys whose
count is still pending. `suppressed_total` gives the count since the start.
At most 4096 keys are tracked; further new keys share one state.

### Redaction and size limits

```cave
use lignite::Level
use lignite::Format

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_fd(1, Format::Logfmt))
    lignite::set_timestamps(&mut log, false)
    lignite::redact_key(&mut log, "ssn")
    lignite::set_limits(&mut log, 16, 3, 65536)
    let e = lignite::event(&mut log, Level::Info, "signup")
    lignite::str(&mut log, e, "user", "ada")
    lignite::str(&mut log, e, "Password", "hunter2")
    lignite::str(&mut log, e, "ssn", "078-05-1120")
    lignite::str(&mut log, e, "bio", "a very long biography indeed")
    lignite::emit(&mut log, e)
    return 0
}
```

```text
level=info msg=signup user=ada Password=*** ssn=*** dropped_fields=1
```

A field whose key is on the redaction list (ASCII case ignored) is stored
without its value. The default list is `password`, `passwd`, `secret`,
`token`, `access_token`, `refresh_token`, `authorization`, `cookie`,
`set-cookie`, `api_key`, `apikey` and `private_key`; `redact_key` adds to
it and `redact_clear` empties it. `secret` hides one field whatever its key.

`set_limits(max_value, max_fields, max_data)` bounds a record: a longer
message or value is cut (never inside a UTF-8 sequence) and marked
`...[+N bytes]`; a field that does not fit is left out and counted in a
final `dropped_fields` field. The defaults are 8192 bytes, 64 fields and
65536 bytes of keys and values; keys are cut at 256 bytes.

### Reading logs back

```cave
fn main() -> i32 {
    let line = std::bytes_from_str("{\"time\":\"+2.500s\",\"level\":\"warn\",\"msg\":\"hot\",\"temp\":81.5,\"fan\":true}")
    match lignite::parse_json(&line) {
        Ok(r) => {
            print(lignite::level_rank(r.level))
            let i = lignite::field_find(&r, "temp")
            print(lignite::field_float(&r, i))
            var out: bytes = seq_new()
            lignite::format_logfmt(&r, &mut out)
            print(&out)
        }
        Err(e) => {
            match e {
                Empty => { print("blank line") }
                Syntax(at) => { print(at) }
            }
        }
    }
    return 0
}
```

```text
3
81.5
time=+2.500s level=warn msg=hot temp=81.5 fan=true
```

`parse_json` and `parse_logfmt` read the lines lignite writes, so a log can
be filtered or converted (`examples/tail-json` does this). Formatting a
parsed line gives back the same bytes. They also accept other JSON objects
and logfmt lines: numbers become `Int` or `Float` fields, `null` and nested
values are kept as their JSON text, and a time is recognised in either of
lignite's forms (an RFC 3339 time with an offset is converted to UTC).
Errors carry the byte offset of the problem.

### Metrics

```cave
fn main() -> i32 {
    var m = lignite::metrics_new()
    var reqs = -1
    var lat = -1
    match lignite::counter_family(&mut m, "http_requests_total", "Requests served.", "method,code") {
        Ok(id) => { reqs = id }
        Err(e) => { return 1 }
    }
    var bounds: [f64] = seq_new()
    push(bounds, 0.1)
    push(bounds, 0.5)
    match lignite::histogram(&mut m, "http_request_seconds", "Request time.", &bounds) {
        Ok(id) => { lat = id }
        Err(e) => { return 1 }
    }
    let ok = lignite::series2(&mut m, reqs, "GET", "200")
    lignite::inc(&mut m, ok)
    lignite::inc(&mut m, ok)
    let failed = lignite::series2(&mut m, reqs, "POST", "500")
    lignite::inc(&mut m, failed)
    lignite::observe_ms(&mut m, lat, 40)
    lignite::observe_ms(&mut m, lat, 700)

    var out: bytes = seq_new()
    lignite::format_prometheus(&m, &mut out)
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
# HELP http_requests_total Requests served.
# TYPE http_requests_total counter
http_requests_total{method="GET",code="200"} 2
http_requests_total{method="POST",code="500"} 1
# HELP http_request_seconds Request time.
# TYPE http_request_seconds histogram
http_request_seconds_bucket{le="0.1"} 1
http_request_seconds_bucket{le="0.5"} 1
http_request_seconds_bucket{le="+Inf"} 2
http_request_seconds_sum 0.74
http_request_seconds_count 2
```

A `Metrics` value holds families (a name, help text, a type and label
names) and their series (one per combination of label values). `counter`,
`gauge` and `histogram` register a family without labels and return the id
of its single series; the `_family` forms take label names and return a
family id, and `series`, `series2`, `series3` or `series_of` find or make a
series. Registration checks the names and buckets and returns a
`MetricError`; operations given a bad id do nothing. Counters only go up
(a negative or NaN `add` is ignored). Histogram buckets are upper bounds,
inclusive, with `+Inf` always last; `default_buckets`, `linear_buckets` and
`exponential_buckets` make bounds, and `observe_ms` records milliseconds as
seconds. `timer_start` and `timer_ms` measure spans with the logger's
clock. There is no HTTP server here: write the exposition wherever the
program serves it, such as the handler of a `/metrics` request.

### Testing code that logs

```cave
use lignite::Level
use lignite::Logger

fn handle(log: &mut Logger, user: &str) {
    let e = lignite::event(log, Level::Info, "login")
    lignite::str(log, e, "user", user)
    lignite::emit(log, e)
}

fn main() -> i32 {
    var log = lignite::logger_with(lignite::sink_capture())
    handle(&mut log, "ada")
    print(lignite::captured_count(&log, 0))
    match lignite::captured(&log, 0, 0) {
        Some(r) => {
            var v: bytes = seq_new()
            let ok = lignite::field_text(&r, lignite::field_find(&r, "user"), &mut v)
            print(&v)
        }
        None => { return 1 }
    }
    return 0
}
```

```text
1
ada
```

## API

### Types

| Type | Variants or fields |
|---|---|
| `enum Level` | `Trace`, `Debug`, `Info`, `Warn`, `Error`, `Fatal`, `Off` |
| `enum Format` | `Json`, `Logfmt`, `Console`, `Template` |
| `enum Kind` | `Str`, `Bytes`, `Int`, `Float`, `Bool`, `Duration`, `Error`, `Redacted` (the type of a field) |
| `struct Record` | `level`, `time_kind` (0 none, 1 uptime, 2 Unix), `time_ms`, `msg`, `name`, `data`, `fields: [Field]`, `dropped`, `max_value`, `max_fields`, `max_data` |
| `struct Field` | `kind`, key at `data[ks:ke]`, text value at `data[vs:ve]`, number in `i` or `f` |
| `struct Event` | `on: bool`, `slot`, `id`: a handle to a record being built |
| `struct Logger` | threshold, rules, name, context, scopes, scratch records, `sinks: [Sink]`, clock, redaction list, limits, samplers, `emitted` |
| `struct Sink` | one destination; make it with a `sink_*` function and adjust it before `add_sink` |
| `struct SinkStats` | `records`, `bytes`, `write_errors`, `dropped`, `blocked`, `rotations`, `rotate_errors` |
| `struct Civil` | `year: i64`, `month: i32`, `day: i32` |
| `enum ParseError` | `Empty`, `Syntax(i32)` (byte offset) |
| `enum SpecError` | `BadLevel(i32)`, `EmptyName(i32)` (byte offset of the item) |
| `enum MetricKind` | `Counter`, `Gauge`, `Histogram` |
| `enum MetricError` | `BadName`, `DuplicateName`, `BadLabelName(i32)`, `DuplicateLabel(i32)`, `BadBuckets(i32)`, `TooMany` |
| `struct Metrics` | `families: [Family]`, `series: [Series]`, `max_series`, `refused`, and two indexes |
| `struct Family`, `struct Series` | a metric family and one of its series |
| `struct Clock`, `Rule`, `Scope`, `Slot`, `Sampler` | parts of a `Logger`, public so that its fields can be read |

Read the fields of these structs freely; change a `Logger`, `Sink` or
`Metrics` through the functions.

### Logging

| Function | What it does |
|---|---|
| `logger() -> Logger` | A logger with a console sink on standard error. |
| `logger_with(sink: Sink) -> Logger` | A logger with one sink. |
| `logger_empty() -> Logger` | A logger with no sinks. |
| `trace`, `debug`, `info`, `warn`, `error`, `fatal` `(log: &mut Logger, msg: &str)` | Log a message; `fatal` also flushes every sink. |
| `log(log: &mut Logger, level: Level, msg: &str)`, `log_bytes(..., msg: &[u8])` | Log a message at a level given as a value. |
| `event(log: &mut Logger, level: Level, msg: &str) -> Event`, `event_bytes` | Start a record; off when the level is disabled. |
| `str`, `text`, `err`, `bytes`, `int`, `float`, `bool`, `duration_ms`, `secret` `(log, e: Event, key: &str, value)` | Add a field to an event (`text`, `err` and `bytes` take `&[u8]`). |
| `elapsed(log: &mut Logger, e: Event, key: &str, start_ms: i64)` | Add the time since `timer_start` as a duration. |
| `emit(log: &mut Logger, e: Event)` | Send the record to the sinks and release the event. |
| `cancel(log: &mut Logger, e: Event)` | Release an event without sending it. |
| `emit_record(log: &mut Logger, r: &Record)` | Send a record built by hand or parsed, as it is. |
| `enabled(log: &Logger, level: Level) -> bool` | Whether a record at `level` would be made. |
| `set_level(log: &mut Logger, level: Level)` | Set the default threshold. |
| `set_levels(log: &mut Logger, spec: &str) -> Result<i32, SpecError>`, `set_levels_bytes` | Set levels from a spec such as `info,db=debug`; returns the number of component rules. |
| `set_name(log: &mut Logger, name: &str)` | Set the component name (`logger` in the output). |
| `with_str`, `with_text`, `with_int`, `with_bool` `(log, key: &str, value)`, `with_pid(log)` | Attach a context field to every later record. |
| `scope_begin(log)`, `scope_named(log, name: &str)`, `scope_end(log)`, `scope_depth(log) -> i32` | Save and restore the context and name. |
| `redact_key(log: &mut Logger, key: &str)`, `redact_clear(log)` | Change the redaction list. |
| `set_limits(log: &mut Logger, max_value: i32, max_fields: i32, max_data: i32)` | Size limits of later records. |
| `set_timestamps(log: &mut Logger, on: bool)` | Put a time on records or not. |
| `set_unix_time(log: &mut Logger, unix_ms: i64)`, `clear_unix_time(log)` | Give or take away the wall-clock time. |
| `clock_manual(log: &mut Logger, mono_ms: i64)`, `clock_advance(log, ms: i64)` | Drive the clock by hand. |
| `uptime_ms(log: &Logger) -> i64`, `unix_ms(log: &Logger) -> Option<i64>` | Read the clock. |
| `timer_start(log: &Logger) -> i64`, `timer_ms(log: &Logger, start_ms: i64) -> i64` | Measure a span in milliseconds. |
| `event_sampled(log, level, key: &str, every: i64, msg: &str) -> Event` | Let through one record in `every` per key. |
| `event_limited(log, level, key: &str, per_second: i64, burst: i64, msg: &str) -> Event` | Let records through a token bucket per key. |
| `suppressed_total(log: &Logger, key: &str) -> i64` | Records held back for a key so far. |
| `report_suppressed(log: &mut Logger, level: Level) -> i32` | Emit a summary for each key with pending held-back records. |
| `max_sampler_keys() -> i32` | 4096. |

### Sinks

| Function | What it does |
|---|---|
| `sink_fd(fd: i32, format: Format) -> Sink` | Write to a descriptor the program owns. |
| `sink_stderr() -> Sink` | Console format on standard error, coloured when allowed. |
| `sink_file(path: &str, format: Format, max_size: i64, keep: i32) -> Sink`, `sink_file_bytes(path: &[u8], ...)` | Append to a file with size rotation (`max_size <= 0`: none). |
| `sink_ring(capacity: i32, format: Format) -> Sink` | Keep the last `capacity` lines in memory. |
| `sink_capture() -> Sink` | Keep every record, for tests. |
| `sink_null() -> Sink` | Count and drop. |
| `sink_level(s: &mut Sink, level: Level)` | The lowest level the sink takes. |
| `sink_format(s: &mut Sink, format: Format)`, `sink_color(s, on: bool)`, `sink_template(s, template: &str)` | Output format, colour, template. |
| `sink_buffer(s: &mut Sink, size: i32)` | Buffer up to `size` bytes (0: write each record). |
| `sink_flush_level(s: &mut Sink, level: Level)` | Flush at once on records at or above `level` (default `Warn`). |
| `sink_pending_limit(s: &mut Sink, size: i32)` | Bytes held while the descriptor would block (default 1 MiB). |
| `ring_dump_on(s: &mut Sink, level: Level, fd: i32)` | Dump and empty the ring when a record at or above `level` arrives. |
| `add_sink(log: &mut Logger, sink: Sink) -> i32` | Add a sink; returns its id. |
| `set_sink_level(log: &mut Logger, id: i32, level: Level)` | Change a sink's level later. |
| `sink_stats(log: &Logger, id: i32) -> SinkStats` | A sink's counters. |
| `sink_pending(log: &Logger, id: i32) -> i32` | Bytes waiting in a sink's buffer. |
| `flush(log: &mut Logger)` | Write every buffer. |
| `close(log: &mut Logger)` | Flush and close the files of file sinks. |
| `ring_count(log, id) -> i32`, `ring_snapshot(log, id, out: &mut bytes) -> i32`, `ring_dump(log, id, fd: i32) -> bool` | Read or dump a ring sink. |
| `captured_count(log, id) -> i32`, `captured(log, id, index) -> Option<Record>`, `captured_text(log, id, index, format, out) -> bool`, `captured_clear(log, id)` | Read a capture sink. |

### Records, formats and parsers

| Function | What it does |
|---|---|
| `record_new(level: Level, msg: &str) -> Record` | An empty record with the default limits. |
| `record_set_msg(r: &mut Record, msg: &[u8])`, `record_set_name(r, name: &[u8])`, `record_set_time(r, kind: i32, ms: i64)` | Set the message, logger name or time. |
| `add_str`, `add_error`, `add_bytes` `(r: &mut Record, key: &[u8], value: &[u8])` | Add a text, error-text or binary field. |
| `add_int(r, key, value: i64)`, `add_float(r, key, value: f64)`, `add_bool(r, key, value: bool)`, `add_duration_ms(r, key, ms: i64)`, `add_redacted(r, key)` | Add other fields. |
| `record_finish(r: &mut Record)` | Add `dropped_fields` if the limits refused fields. |
| `record_clone(r: &Record) -> Record` | A copy. |
| `field_count(r) -> i32`, `field_find(r, key: &str) -> i32`, `field_kind(r, i) -> Kind`, `field_int(r, i) -> i64`, `field_float(r, i) -> f64`, `field_key(r, i, out) -> bool`, `field_text(r, i, out) -> bool` | Read fields. |
| `format_json(r: &Record, out: &mut bytes)` | One JSON object, no newline. |
| `format_logfmt(r: &Record, out: &mut bytes)` | One logfmt line, no newline. |
| `format_console(r: &Record, color: bool, out: &mut bytes)` | The console format, no final newline. |
| `format_template(r: &Record, template: &[u8], out: &mut bytes)` | Through a template. |
| `format_record(r, format: Format, color: bool, template: &[u8], out)` | Any of the four. |
| `parse_json(line: &[u8]) -> Result<Record, ParseError>` | Read one JSON object. |
| `parse_logfmt(line: &[u8]) -> Result<Record, ParseError>` | Read one logfmt line. |
| `append_json_string(out, text: &[u8])`, `append_logfmt_value(out, text: &[u8])` | Quote one value. |
| `append_float(out: &mut bytes, x: f64)` | A float as lignite writes it. |
| `utf8_step(text: &[u8], at: i32) -> i32`, `append_utf8_lossy(out, text: &[u8])` | The UTF-8 replacement rule. |

### Levels, time and environment

| Function | What it does |
|---|---|
| `level_rank(level: Level) -> i32`, `level_from_rank(rank: i32) -> Level` | 0 (`Trace`) to 6 (`Off`). |
| `level_name(level: Level) -> str` | `trace` ... `off`. |
| `parse_level(text: &[u8]) -> Option<Level>` | A level name, any case, with aliases. |
| `append_rfc3339(out: &mut bytes, unix_ms: i64)` | `2026-12-14T09:30:00.123Z`. |
| `parse_rfc3339(text: &[u8]) -> Option<i64>` | RFC 3339 to Unix milliseconds. |
| `civil_from_days(days: i64) -> Civil`, `days_from_civil(year: i64, month: i32, day: i32) -> i64`, `is_leap_year(year: i64) -> bool` | Calendar arithmetic. |
| `env_get(name: &str, out: &mut bytes) -> bool` | An environment variable (Linux: `/proc/self/environ`). |
| `env_lookup(environ: &[u8], name: &str, out: &mut bytes) -> bool` | Look a name up in an environment block. |
| `color_allowed(environ: &[u8], is_terminal: bool) -> bool` | A terminal, `NO_COLOR` unset or empty, `TERM` not `dumb`. |

### Metrics

| Function | What it does |
|---|---|
| `metrics_new() -> Metrics` | An empty set. |
| `counter(m, name: &str, help: &str) -> Result<i32, MetricError>`, `gauge(...)`, `histogram(m, name, help, bounds: &[f64])` | Register a metric without labels; returns its series id. |
| `counter_family(m, name, help, labels: &str) -> Result<i32, MetricError>`, `gauge_family(...)`, `histogram_family(m, name, help, labels, bounds)` | Register a family with labels (`"method,code"`); returns the family id. |
| `series(m, family, v: &str) -> i32`, `series2`, `series3`, `series_of(m, family, values: &[bytes]) -> i32` | The series with these label values; -1 on a mismatch or past the limit. |
| `inc(m, id)`, `add(m, id, v: f64)`, `dec(m, id)`, `set(m, id, v: f64)` | Change a counter or gauge. |
| `observe(m, id, v: f64)`, `observe_ms(m, id, ms: i64)` | Record an observation in a histogram. |
| `metric_value(m, id) -> f64`, `metric_count(m, id) -> i64`, `bucket_count(m, id, i: i32) -> i64` | Read a series. |
| `default_buckets() -> [f64]`, `linear_buckets(start, width, count)`, `exponential_buckets(start, factor, count)` | Bucket bounds. |
| `set_max_series(m: &mut Metrics, n: i32)` | Limit the number of series (default 10000). |
| `valid_metric_name(name: &[u8]) -> bool`, `valid_label_name(name: &[u8]) -> bool` | The Prometheus name rules. |
| `format_prometheus(m: &Metrics, out: &mut bytes)` | The text exposition format 0.0.4. |
| `append_prom_float(out: &mut bytes, x: f64)` | A number as the exposition writes it. |

## Format rules

**Text and UTF-8.** Message, name and text values are kept as the bytes
given. On output each ill-formed UTF-8 sequence becomes one U+FFFD per
"maximal subpart" (Unicode chapter 3, as Python's `errors="replace"` and the
WHATWG decoder do), so every line lignite writes is valid UTF-8. Keys are
converted when they are stored.

**JSON.** `{"time":...,"level":...,"msg":...,"logger":...,fields}`, where
`time` is present only when the record has one and `logger` only when it has
a name. Strings escape `"` and `\`, use `\b \f \n \r \t`, and write other
bytes below 0x20 as `\u00XX` (lowercase hex); DEL, `/` and non-ASCII text are
written as they are, which is what Python's
`json.dumps(s, ensure_ascii=False)` does. Integers are decimal. Floats are
the shortest digits that read back to the same value, as Cave's `print`
writes them (`0.25`, `3.0`, `1e+21`, `1e-7`); NaN and the infinities are the
strings `"NaN"`, `"+Inf"`, `"-Inf"`. A duration is a number of seconds
(`1.5`); binary data is a lowercase hex string; a redacted value is
`"***"`. The time is `"2026-12-14T09:30:00.123Z"` or, before
`set_unix_time`, uptime as `"+12.345s"`.

**logfmt.** `time=... level=... msg=... logger=... key=value ...`, one
space between pairs. A value is written in double quotes when it is empty
or holds a space, another byte up to 0x20, `"`, `=` or DEL; inside quotes
`"` and `\` take a backslash, newline, CR and tab are `\n \r \t` and other
control bytes `\u00XX`. A key has bytes up to 0x20, `"`, `=` and DEL
replaced by `_`, and an empty key is `_`. A duration is `1.500s`, binary is
hex, a redacted value is `***`, and NaN and the infinities are bare.

**Duplicates and reserved keys.** The last field with a key wins and is
written where it was added. A field named `time`, `level`, `msg` or
`logger` is written `fields.NAME`, which then counts as its key. logfmt and
the console compare keys after replacing bytes with `_`.

**Prometheus.** `# HELP name text` (when the help text is not empty;
backslash and newline escaped), `# TYPE name counter|gauge|histogram`, then
`name{label="value",...} number` with backslash, double quote and newline
escaped in values. Numbers: `NaN`, `+Inf`, `-Inf`, whole numbers without a
decimal point, others as above. Histograms write cumulative
`name_bucket{...,le="bound"}` lines ending with `le="+Inf"`, then
`name_sum` and `name_count`. No timestamps.

## Behaviour and limits

- No function traps on any input: invalid UTF-8, NUL bytes, huge messages,
  bad ids and handles, failing descriptors and bad paths are all handled.
  Errors are values (`ParseError`, `SpecError`, `MetricError`) or counters
  in `SinkStats`.
- Single-threaded by design, like Cave: nothing is locked.
- No exit hook: call `close` (or `flush`) before `main` returns, and
  `flush` before `proc::fork`. A program that ends without it loses what a
  buffered sink holds. Unbuffered sinks (the default) lose nothing unless
  their descriptor would block.
- File rotation is by size only. Renames are not atomic as a group: a crash
  in the middle of a rotation can leave a gap in the numbering, which the
  next rotation tolerates.
- Records from two processes appending to one file can interleave when a
  write is short (see `fs::open_append`).
- A capture sink keeps every record it is given; it is meant for tests.
- Formatting a record with n fields takes time linear in its size for up
  to 32 fields and expected linear time beyond (a hash map finds
  duplicates). The parsers are linear.
- Metrics hold up to 10000 families and, by default, 10000 series; label
  values are not limited in size.
- `env_get` sees the environment the process started with, not later
  changes (there are none in Cave).

### Speed

Measured with `cave build --release` on an AMD Ryzen 9 8945HX (the
unoptimised binary that `quarry build` makes is several times slower):

| Operation | Time per call |
|---|---|
| `lignite::debug(&mut log, &msg)` below the threshold, message bound once | 0.4 ns |
| `lignite::debug(&mut log, "literal")` below the threshold | 7 ns |
| a disabled `event` with two fields and `emit` | 30 to 36 ns |
| an `event` with two fields to a null sink | 170 to 240 ns |
| the same written as JSON Lines into a ring | 610 to 680 ns |
| the same as logfmt with an RFC 3339 time | 720 to 810 ns |
| a histogram `observe` | 10 to 16 ns |

The difference between the first two rows is the compiler's, not
lignite's: in `cave 0.1.0-beta.1` a string literal passed as a `&str`
argument is copied into a new heap buffer at every call, even when the
callee returns at once. In a hot loop, bind the message to a `let` outside
the loop, or test `lignite::enabled(&log, Level::Debug)` first (well under
a nanosecond).

## Examples

```sh
quarry build --compiler /path/to/cave --manifest examples/demo/quarry.manifest
LOG_LEVEL='info,worker=debug' ./examples/demo/quarry-out /tmp/demo.log

quarry build --compiler /path/to/cave --manifest examples/tail-json/quarry.manifest
./examples/tail-json/quarry-out --level warn /tmp/demo.log
```

- `examples/demo` logs to standard error in the console format, to a
  rotating JSON Lines file and to a flight recorder that dumps on error,
  with context, scopes, a rate limit and redaction, and prints its metrics
  in the Prometheus format at the end. The level spec comes from
  `LOG_LEVEL`.
- `examples/tail-json` reads JSON Lines files (or standard input), and
  writes them in the console format, coloured on a terminal, or as logfmt
  with `--logfmt`; `--level LEVEL` skips lower records. Lines that are not
  JSON objects are copied and counted.
- `examples/wallclock` (optional) gets the wall-clock time from SQLite's
  `julianday('now')` and passes it to `set_unix_time`. It is a workaround
  for Cave's missing clock, not part of lignite, and needs libsqlite3.

## Tests

```sh
cave test tests/lignite_test.cave --dep lignite=src --timeout 300
```

323 tests, nearly all comparing whole output lines byte for byte. They
cover the Unicode replacement examples, RFC 8259 escaping, every field kind
in every format, the duplicate and reserved-key rules, limits and their
markers, RFC 3339 times computed with Python's `datetime` (and every day
from 1600 to 2400 in both directions), the parsers' round trips and error
offsets, the level spec, scopes, redaction, sampling and token buckets on
a manual clock, buffering, a descriptor that would block (a loopback
socket with a small send buffer), a closed peer, bad descriptors, file
rotation on real files (in `$LIGNITE_TEST_DIR`, default `/tmp`), rotation
failure, and the Prometheus exposition. Noise tests feed pseudo-random
bytes to every parser and formatter.

### Cross-checks

The scripts are kept in `_crosscheck/lignite/` beside this package.

- **JSON and logfmt** (`genlog.cave`, `checklog.py`): 100,000 random
  records with 549,342 fields (five seeds), no mismatch. Each record mixes
  random keys (with duplicates and reserved names), every field kind,
  control bytes, quotes, emoji and invalid UTF-8, and times from year 0000
  to 9999. Python rebuilt every expected line independently from the rules
  above (with `json.dumps`, `bytes.decode(errors="replace")` and `datetime`)
  and compared it byte for byte, parsed every JSON line with `json.loads`
  and every logfmt line with a separate parser, and compared the values
  with the generator's record. Lignite's own parsers read every line back
  to the same bytes.
- **Prometheus** (`genprom.cave`, `checkprom.py`): 300 random metric sets
  with 4,352 families, 8,271 series and 23,187 sample lines, no mismatch.
  promtool and `prometheus_client` are not installed here, so the checker
  is a strict reader of the text format written for the purpose; it also
  replays every operation with Python floats and compares the values.
- **RFC 3339** (`gentime.cave`, `checktime.py`): 30,012 timestamps, no
  mismatch. 29,452 are valid, with random offsets, fraction lengths, `t`,
  `z` and space forms and leap seconds, and 560 are invalid. Each was
  parsed and, when valid, formatted again, and compared with Python's
  `datetime`.
- **Floats** (`floats.cave`): `append_float` agrees with `std::append_f64`
  on 4,000,000 values (and on 20,000 more in the test suite).
- **README**: `checkreadme.py` builds and runs every Cave snippet in this
  file and compares its output with the text shown after it.

## License

MIT or Apache-2.0, at your option.
