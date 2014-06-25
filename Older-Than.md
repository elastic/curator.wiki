# Older Than

## Summary

In some [[command]]s, operations are performed on indices "older than" a given number of [[time-unit]]s.

## Flags

* `--older-than` Perform the [[command]] on indices "older than" this number of [[time-unit]]s
* `--time-unit` The time interval between indices, e.g. `hours` or `days` (default: `days`)

This flag **must** come after a [[command]].

## Example

Delete hourly Logstash indices older than 48 hours:

    curator delete --time-unit hours --older-than 48