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
usage: curator bloom [-h] [--timestring TIMESTRING] [--prefix PREFIX]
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
                        Disable bloom filter cache for indices older than n
                        TIME_UNITs
  --delay DELAY         Number of seconds to delay after disabling the bloom
                        filter cache of an index.
```

## Example

Disable the bloom filter for Logstash indices older than 1 day:

    curator bloom --older-than 1