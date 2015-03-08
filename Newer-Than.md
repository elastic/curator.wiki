# Newer Than

## Summary

In [[Index Selection]] and [[Snapshot Selection]], filter indices "newer than" a
given number of [[time-unit]]s.  The indices must also have a [[timestring]].

## Flags

* `--newer-than` Include only indices older than _n_ [[time-unit]]s
* `--time-unit` Unit of time to reckon by.  Can be one of
[hours|days|weeks|months]
* `--timestring` [Python strftime](http://strftime.org) string to match your
index definition. 2014.07.15 would be `%Y.%m.%d`


This flag **must** come after the [[indices]] or [[snapshots]] [[sub-command]].

## Example

Snapshot daily Logstash indices newer than 2 days:

    curator snapshot --repository REPO indices --time-unit days --newer-than 2 --timestring '%Y.%m.%d' --prefix logstash
