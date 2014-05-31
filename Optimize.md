# Optimize

## Summary
Optimize is a bit of a misnomer. It is in actuality a Lucene forceMerge operation. With time-series data in a per-day index, Lucene does a good job of keeping the number of segments low. However, if no new data is being ingested, no further segment merging will happen. There are some minor performance benefits from merging segments down to a smaller count, but a greater benefit when it comes to restarts [e.g. version upgrades, etc.] after a shutdown: with fewer segments to have to validate, the cluster comes back up sooner.

### Segment count
Curator counts the number of segments per shard before performing an optimize call.  If the count is at or below the threshold (default is 2 segments per shard) it will skip optimizing that index.  In this manner, indices are not optimized repeatedly.

### A word about timeouts
With some operations (e.g. `--optimize`) the default behavior is to wait until the operation is complete before proceeding with the next step. Since these operations can take quite a long time it is advisable to set `--timeout` to a high value (e.g. a minimum of 3600 [1 hour] for optimize operations).

## Flags

* `-t` or `--timeout` Recommend no less than 3600 for optimize operations.  Default is 30 [seconds].
* `-o` or `--optimize` Optimize indices older than specified number of days. 
* `--max_num_segments` The threshold number of segments *per shard* to optimize to.  Default is 2.

## Examples

Optimize Logstash indices older than 2 days to 2 segments per shard (the default):

    curator --timeout 7200 --optimize 2

Optimize Logstash indices older than 2 days to 1 segment per shard:

    curator --timeout 7200 --optimize 2 --max_num_segments 1