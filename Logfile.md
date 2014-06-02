# Logfile

## Summary
The logfile flag allows curator log output to be sent to the specified file name.

## Flags
* `-l` or `--logfile` Target file for log output.  Default: `STDOUT`
* `--loglevel` See [[Loglevel]].  Which severity level to log.

## Example
Delete Logstash indices older than 30 days, and log output to `/tmp/curator.log`:

   curator --delete 30 --logfile /tmp/curator.log