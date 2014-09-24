# Loglevel

## Summary
Set the minimum acceptable log severity to display.  Default: `INFO`

## Flags
* `--logfile` Target file for log output. Default: `STDOUT` See [[Logfile]].
* `--loglevel` The minimum severity level to log.  Default: `INFO`

These flags **must** come before any [[command]].

## Example.
Delete Logstash indices older than 30 days, send only `WARN` or higher log severity output to `/tmp/curator.log`:

    curator --logfile /tmp/curator.log --loglevel WARN delete --older-than 30