# Logfile

## Summary
The logfile flag allows curator log output to be sent to the specified file name.

## Flags
* `--logfile` Target file for log output.  Default: `STDOUT`
* `--loglevel` The minimum severity level to log.  Default: `INFO` See [[Loglevel]]

These flags **must** come before any [[command]].

## Example
Set log output to `/tmp/curator.log`:

   curator --logfile /tmp/curator.log <<command>> <<flags>>
