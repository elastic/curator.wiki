# Disable Bloom Filter Cache

## Summary
From the [Elasticsearch Bloom Filter Posting Format documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-codec.html#bloom-postings)
> It can sometime make sense to disable bloom filters. For instance, if you are logging into an index per day, and you have thousands of indices, the bloom filters can take up a sizable amount of memory. For most queries you are only interested in recent indices, so you don’t mind CRUD operations on older indices taking slightly longer.
> 
> In these cases you can disable loading of the bloom filter on a per-index basis by updating the index settings

This setting is especially relevant to Logstash and Marvel use-cases.  The `bloom` [[command]] allows you to disable the bloom filter cache for indices older than the specified number of days.

## Flags

```
$ curator bloom --help
usage: curator bloom [-h] [-p PREFIX] [--timestring TIMESTRING]
                        [-T TIME_UNIT] --older-than OLDER_THAN
                        [--exclude-pattern EXCLUDE_PATTERN]

optional arguments:
  -h, --help            show this help message and exit
  -p PREFIX, --prefix PREFIX
                        Prefix for the indices. Indices that do not have this
                        prefix are skipped. Default: logstash-
  --timestring TIMESTRING
                        Python strftime string to match your index definition,
                        e.g. 2014.07.15 would be %Y.%m.%d
  -T TIME_UNIT, --time-unit TIME_UNIT
                        Unit of time to reckon by: [hours|days|weeks] Default:
                        days
  --older-than OLDER_THAN
                        Disable bloom filter cache for indices older than n
                        TIME_UNITs
  --exclude-pattern EXCLUDE_PATTERN
                        Exclude indices matching provided pattern, e.g.
                        2014.06.08
```

## Example

Disable the bloom filter for Logstash indices older than 1 day:

    curator bloom --older-than 1