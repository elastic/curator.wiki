# Logformat

## Summary
Change the formatting of the log output. Default is `default`

## Flags
* `--logformat` `[default|logstash]` Determine output formatting. Default is `default`.

These flags **must** come before any [[command]].

## Example.
Delete Logstash indices older than 30 days, log in `logstash` format to `/tmp/curator.log`:

    curator --logfile /tmp/curator.log --logformat logstash delete --older-than 30

The contents of `/tmp/curator.log` should look similar to this:

```
{"@timestamp":"2014-07-24T15:47:34.741Z", "loglevel":"INFO", "function":"main", "linenum":"685", "message":"Job starting..."}
{"@timestamp":"2014-07-24T15:47:34.746Z", "loglevel":"INFO", "function":"command_loop", "linenum":"543", "message":"Beginning DELETE operations..."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.12 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.13 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.14 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.15 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.16 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.17 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.754Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.18 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.19 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.20 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.21 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.22 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.23 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"find_expired_data", "linenum":"314", "message":"logstash-2014.07.24 is within the threshold period (30 days)."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"command_loop", "linenum":"580", "message":"DELETE index operations completed."}
{"@timestamp":"2014-07-24T15:47:34.755Z", "loglevel":"INFO", "function":"main", "linenum":"720", "message":"Done in 0:00:00.030173."}
```