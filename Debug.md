# Debug

## Summary
Enable debug logging to [[logfile]].  This flag will will override [[loglevel]].

## Flags
* `--debug` Enable debug logging.
* `--logfile` Target file for log output. Default: `STDOUT` See [[Logfile]].
* `--loglevel` The minimum severity level to log.  Default: `INFO`.
See [[Loglevel]]

These flags **must** come before the [[command]].

## Example
Enable debug output (to `STDOUT`, the default):

    curator --debug <<command>> <<flags>> 
