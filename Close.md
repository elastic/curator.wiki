# Close

## Summary
From the [Elasticsearch Open/Close API documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/indices-open-close.html)
> The open and close index APIs allow to close an index, and later on re-open it. A closed index has almost no overhead on the cluster (except for maintaining its metadata & the disk space it consumes), and is blocked for read/write operations. A closed index can be opened which will then go through the normal recovery process.

Sometimes it makes sense to close an index so as to reduce cluster overhead, but meet data retention requirements.  The `close` command makes it possible to do in a scripted way.

## Flags

```
$ curator close --help
usage: curator close [-h] [--timestring TIMESTRING] [--prefix PREFIX]
                     [--suffix SUFFIX] [--time-unit TIME_UNIT]
                     [--exclude-pattern EXCLUDE_PATTERN] --older-than
                     OLDER_THAN

optional arguments:
  -h, --help            show this help message and exit
  --timestring TIMESTRING
                        Python strftime string to match your index definition,
                        e.g. 2014.07.15 would be %Y.%m.%d
  --prefix PREFIX       Define a prefix. Index name = PREFIX + TIMESTRING +
                        SUFFIX. Default: logstash-
  --suffix SUFFIX       Define a suffix. Index name = PREFIX + TIMESTRING +
                        SUFFIX. Default: Empty
  --time-unit TIME_UNIT
                        Unit of time to reckon by: [hours|days|weeks|months]
                        Default: days
  --exclude-pattern EXCLUDE_PATTERN
                        Exclude indices matching provided pattern, e.g.
                        2014.06.08
  --older-than OLDER_THAN
                        Close indices older than n TIME_UNITs
```

## Example

Close Logstash indices older than 15 days:

    curator close --older-than 15