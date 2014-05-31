# Close

## Summary
From the [Elasticsearch Open/Close API documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/indices-open-close.html)
> The open and close index APIs allow to close an index, and later on re-open it. A closed index has almost no overhead on the cluster (except for maintaining its metadata & the disk space it consumes), and is blocked for read/write operations. A closed index can be opened which will then go through the normal recovery process.

Sometimes it makes sense to close an index so as to reduce cluster overhead, but meet data retention requirements.  The `--close` option makes it possible to do in a scripted way.

## Flags

* `-c` or `--close` Close indices older than the specified number of days.

## Example

Close Logstash indices older than 15 days:

    curator --close 15