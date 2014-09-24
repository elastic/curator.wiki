# Prefix

## Summary
In order to restrict behavior to only certain indices, curator expects each index to be prefixed.  For example, if your Logstash indices follow the default pattern, they are created in the pattern of `logstash-YYYY.MM.dd`.  The prefix in this example is `logstash-`, or *everything up to the [[timestring]]* of `YYYY.MM.dd`.  Another commonly used prefix is `.marvel-`, used in conjunction with Elasticsearch Marvel indices.  

Typically an index name would fit the pattern of [[prefix]] + [[timestring]] + [[suffix]], where prefix and suffix can be empty.

## Flags

* `--prefix` Prefix that indices must match.  Default: `logstash-`.
* `--suffix` Suffix that indices must match.  Default: `''` (empty).

This flag will appear in the `--help` output of related commands.  This flag **must** appear _after_ the [[command]].

## Example

Delete indices older than 7 days with prefix `.marvel-`:

    curator delete --older-than 7 --prefix .marvel-