# Changelog

## 0.1.0

First version.

- Loggers passed by `&mut`: levels `Trace` to `Fatal` and `Off`;
  `trace`, `debug`, `info`, `warn`, `error`, `fatal`, `log`, `log_bytes`;
  events with ordered typed fields (`event`, `str`, `text`, `err`, `bytes`,
  `int`, `float`, `bool`, `duration_ms`, `elapsed`, `secret`, `emit`,
  `cancel`) built in reusable scratch records; `emit_record`.
- Context fields (`with_str`, `with_text`, `with_int`, `with_bool`,
  `with_pid`) and scopes (`scope_begin`, `scope_named`, `scope_end`).
- Formats: JSON Lines, logfmt, a console format with optional colour, and
  line templates; `parse_json` and `parse_logfmt` read the output back.
  Ill-formed UTF-8 is replaced by U+FFFD by the Unicode maximal-subpart rule.
- Time: uptime from the monotonic clock, or RFC 3339 UTC after
  `set_unix_time`; a manual clock for tests; `append_rfc3339`,
  `parse_rfc3339` and Hinnant's civil-date functions.
- Sinks: descriptor, file with size rotation, ring buffer with dump on a
  level, capture, null; per-sink level and format, buffering flushed on
  size, level and request, partial and blocked writes handled, failures
  counted in `SinkStats`.
- Controls: per-component level specs (`info,db=debug`), per-key sampling
  and token-bucket rate limits with suppression counts and
  `report_suppressed`, redaction by key, size limits with truncation
  markers.
- Metrics: counters, gauges and histograms with labels, and the Prometheus
  text exposition format.
- Examples: `demo`, `tail-json`, and the optional `wallclock` (wall-clock
  time from SQLite).
