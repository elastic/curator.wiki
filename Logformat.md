# Logformat

## Summary
Change the formatting of the log output. Default is `default`

## Flags
* --logformat TEXT   Log output format [default|logstash].

This flags **must** come before any [[command]].

## Example.
Set log format to `logstash` and log to `/tmp/curator.log`:

    curator --logfile /tmp/curator.log --logformat logstash <<command>> <<flags>>
