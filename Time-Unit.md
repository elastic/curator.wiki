# Time Unit

## Summary

In some commands, you can specify a unit of time to help with index naming.  The current time units are `days` (the default) and `hours`.

## Flags

* `--time-unit` The time interval between indices, e.g. `hours` or `days` (default: `days`)

This flag **must** come after any [[command]].

## Example

Delete hourly Logstash indices older than 48 hours:

    curator delete --time-unit hours --older-than 48