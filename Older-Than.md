# Older Than

## Summary

In [[Index Selection]] and [[Snapshot Selection]], filter indices "older than" a
given number of [[time-unit]]s.  The indices must also have a [[timestring]].

## Flags

* `--older-than` Include only indices older than _n_ [[time_unit]]s
* `--time-unit` Unit of time to reckon by.  Can be one of
[hours|days|weeks|months]
* `--timestring` [Python strftime](http://strftime.org) string to match your
index definition. 2014.07.15 would be `%Y.%m.%d`


This flag **must** come after the [[indices]] or [[snapshots]] [[sub-command]].

## Example

Delete hourly Logstash indices older than 48 hours:

    curator delete indices --time-unit hours --older-than 48 --timestring '%Y.%m.%d.%H' --prefix logstash
