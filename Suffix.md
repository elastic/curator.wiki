# Suffix

## Summary
In order to restrict behavior to only certain indices, curator expects the user to define how to match indices.  For example, if your Logstash indices follow the default pattern, they are created in the pattern of `logstash-YYYY.MM.dd`.  The prefix in this example is `logstash-`, or *everything up to the [[timestring]]* of `YYYY.MM.dd`.  Another commonly used prefix is `.marvel-`, used in conjunction with Elasticsearch Marvel indices.  

Regular expressions are supported in suffixes since Curator v2.0.

Suffixes allow additional flexibility, in that you can have indices like:

 - `prefix-YYYY.MM.dd-suffix`
 - `YYYY.MM.dd-suffix`
 - `YYYY.MM.dd` (where both prefix and suffix are empty).

To curator, an index name fits the pattern [[prefix]] + [[timestring]] + [[suffix]], where prefix and suffix can be empty.

## Flags

* `--prefix` Prefix that indices must match.  Default: `logstash-`.
* `--suffix` Suffix that indices must match.  Default: `''` (empty).

This flag will appear in the `--help` output of related commands.  This flag **must** appear _after_ the [[command]].

## Example

Delete indices older than 7 days with suffix `prod` and [[timestring]] `%Y.%m.%d` (the default):

    curator delete --older-than 7 --prefix '' --suffix 'prod'