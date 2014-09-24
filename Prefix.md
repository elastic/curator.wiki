# Prefix

## Summary
In order to restrict behavior to only certain indices, curator expects the user to define how to match indices.  For example, if your Logstash indices follow the default pattern, they are created in the pattern of `logstash-YYYY.MM.dd`.  The prefix in this example is `logstash-`, or *everything up to the [[timestring]]* of `YYYY.MM.dd`.  Another commonly used prefix is `.marvel-`, used in conjunction with Elasticsearch Marvel indices.

Regular expressions are supported in prefixes since Curator v2.0.

A [[suffix]] can add more flexibility in index naming.  

To curator, an index name fits the pattern [[prefix]] + [[timestring]] + [[suffix]], where prefix and suffix can be empty.

## Flags

* `--prefix` Prefix that indices must match.  Default: `logstash-`.
* `--suffix` Suffix that indices must match.  Default: `''` (empty).

This flag will appear in the `--help` output of related commands.  This flag **must** appear _after_ the [[command]].

## Example

Delete indices older than 7 days with prefix `.marvel-`:

    curator delete --older-than 7 --prefix .marvel-