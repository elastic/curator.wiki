# Examples

## [[Delete]] indices

Delete indices older than 30 days:

    curator --host my-elasticsearch --delete 30
    
You can also use `-d` in place of `--delete`

## [[Close]] indices

Close indices older than 14 days:

    curator --host my-elasticsearch --close 14

You can also use `-c` in place of `--close`

## [[Disable bloom filter cache]] for indices

Disable bloom filter for indices older than 1:

    curator --host my-elasticsearch --bloom 1

You can also use `-b` in place of `--bloom`

## [[Optimize]] (Lucene forceMerge) indices

*Optimize* is a bit of a misnomer.  It is in actuality a Lucene forceMerge operation. With time-series data in a per-day index, Lucene does a good job of keeping the number of segments low.  However, if no new data is being ingested, no further segment merging will happen.  There are some minor performance benefits from merging segments down to a smaller count, but a greater benefit when it comes to restarts [e.g. version upgrades, etc.] after a shutdown: with fewer segments to have to validate, the cluster comes back up sooner.

Optimize (Lucene forceMerge) indices older than 2 days to 2 segments per shard (the default is 2):

    curator --host my-elasticsearch --timeout 7200 --optimize 2

Optimize (Lucene forceMerge) indices older than 2 days to 1 segment per shard:

	curator --host my-elasticsearch --timeout 7200 --optimize 2 --max_num_segments 1
	
You can also use `-t` in place of `--timeout`, and `-o` in place of `--optimize`

Please note that `--timeout 7200` is specified in each case.  Since the optimize operation can take a long time, curator may disconnect and fail to continue with further operations if the timeout is not set high enough.  This number may need to be higher, or could be reduced depending on your scenario.  The log file will tell you how long it took to perform previous operations, which you could use as a guideline.

## [[Delete]] by space

Keep 1024GB (1TB) of data in elasticsearch:

    curator --host my-elasticsearch --curation-style space --disk-space 1024

You can also use `-C` in place of `--curation-style`, and `-g` in place of `--disk-space`.

Note that when using size to determine which indices to keep, having closed
indices will cause inaccuracies since they cannot be added to the overall size.
This is only an issue if you have closed some indices that are not your oldest
ones.

## Index [[Routing Allocation]]

You can use curator to apply routing tags to your indices.  This is useful for migrating stale indices from your heavy-duty indexing boxes to slower-hardware search boxes.  Read more [here](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/modules-cluster.html#allocation-filtering) about the `index.routing.allocation.require.*` settings.  In order for the index-level settings to work, you must also have corresponding node-level settings.

Apply setting `index.routing.allocation.tag=done_indexing` to indices older than 2 days:

	curator --host my-elasticsearch --require 2 --require_rule tag=done_indexing
	
You can also use `-r` in place of `--require`

## [[Show indices]] matching prefix

Display a list of all indices matching [[prefix]] (`logstash-` by default):

	curator --host my-elasticsearch --show-indices