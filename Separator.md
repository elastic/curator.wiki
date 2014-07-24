# Separator

## This argument exists only in versions < 1.2.0

***

## Summary
By default, Logstash creates indices in a pattern of `logstash-YYYY.MM.dd`.  The [[prefix]] is `logstash-` while the _date_ separator is `.`.  If you have created a custom date pattern, you can change the separator character with the `--separator` flag.

## Flags

* `-s` or `--separator` The date string separator.  Default is `.`

This flag **must** appear _after_ any associated [[command]].

## Example
Delete indices older than 30 days with a [[prefix]] of `logs-` and a date separator of `_`:

    curator delete --older-than 30 --prefix logs- --separator _ 