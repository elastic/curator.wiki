# Debug

## Summary
Enable debug logging to [[logfile]].  This flag will will override [[loglevel]].

## Flags
* `-D` or `--debug` Enable debug logging.
* `--logfile` Target file for log output. Default: `STDOUT` See [[Logfile]].
* `--loglevel` The minimum severity level to log.  Default: `INFO` See [[Loglevel]]

These flags **must** come before the [[command]].

## Example
Delete Logstash indices older than 30 days, and enable debug output (to `STDOUT`, the default):

    curator --debug delete 30