# Prefix

## Summary
In order to restrict behavior to only certain indices, curator expects each index to be prefixed.  For example, if your Logstash indices follow the default pattern, they are created in the pattern of `logstash-YYYY.MM.dd`.  The prefix in this example is `logstash-`, or everything up to the date string of `YYYY.MM.dd`.  Another commonly used prefix is `.marvel-`, used in conjunction with Elasticsearch Marvel indices.

## Flags

* `-p` or `--prefix` Prefix that indices must match.  Default: `logstash-`.

## Example

Delete indices older than 7 days with prefix `.marvel-`:

    `curator --host my-elasticsearch --delete 7 --prefix .marvel-`
