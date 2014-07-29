# Time Unit

## Summary

In some [[command]]s, you can specify a unit of time to help with index naming.  The current time units are `days` (the default), `hours`, `weeks` _(new in v1.2.0)_, and `months` _(new in v1.2.2)_.

## Flags

* `--time-unit` The time interval between indices, e.g. `hours`, `days`, `weeks`, or `months`(default: `days`)
* `--older-than` Perform the [[command]] on indices "older than" this number of time-units

This flag **must** come after a [[command]].

## Example

Delete hourly Logstash indices older than 48 hours:

    curator delete --time-unit hours --older-than 48