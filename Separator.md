# Separator

## Summary
By default, Logstash creates indices in a pattern of `logstash-YYYY.MM.dd`.  The [[prefix]] is `logstash-` while the _date_ separator is `.`.  If you have created a custom date pattern, you can change the separator character with the `--separator` flag.

## Flags

* `-s` or `--separator` The date string separator.  Default is `.`

## Example
Delete indices older than 30 days with a [[prefix]] of `logs-` and a date separator of `_`:

    curator --prefix logs- --separator _ --delete 30