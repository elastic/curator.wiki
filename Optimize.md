# Optimize

## Summary
Optimize is a bit of a misnomer. It is in actuality a Lucene forceMerge operation. With time-series data in a per-day index, Lucene does a good job of keeping the number of segments low. However, if no new data is being ingested, no further segment merging will happen. There are some minor performance benefits from merging segments down to a smaller count, but a greater benefit when it comes to restarts [e.g. version upgrades, etc.] after a shutdown: with fewer segments to have to validate, the cluster comes back up sooner.

### Segment count
Curator counts the number of segments per shard before performing an optimize call.  If the count is at or below the threshold (default is 2 segments per shard) it will skip optimizing that index.  In this manner, indices are not optimized repeatedly.

### A word about timeouts
With some commands (e.g. `optimize`) the default behavior is to wait until the operation is complete before proceeding with the next step. Since these operations can take quite a long time it is advisable to set `--timeout` to a high value.  If one is not set, a default of 6 hours (21600 seconds) will be applied.

## Flags
```
$ curator optimize --help
usage: curator optimize [-h] [--timestring TIMESTRING] [--prefix PREFIX]
                        [--suffix SUFFIX] [--time-unit TIME_UNIT]
                        [--exclude-pattern EXCLUDE_PATTERN] --older-than
                        OLDER_THAN [--max_num_segments MAX_NUM_SEGMENTS]
                        [--delay DELAY]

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
                        Optimize indices older than n TIME_UNITs
  --max_num_segments MAX_NUM_SEGMENTS
                        Optimize segment count to n segments per shard.
  --delay DELAY         Number of seconds to delay after optimizing an index.
```

## Examples

Optimize Logstash indices older than 2 days to 2 segments per shard (the default):

    curator optimize --older-than 2

Optimize Logstash indices older than 2 days to 1 segment per shard:

    curator optimize --older-than 2 --max_num_segments 1