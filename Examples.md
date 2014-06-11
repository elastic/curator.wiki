# Examples

## [[Delete]] indices

Delete indices older than 30 days:

    curator delete --older-than 30

Keep 1024GB (1TB) of data in elasticsearch:

    curator delete --disk-space 1024

## [[Close]] indices

Close indices older than 14 days:

    curator close --older-than 14

## [[Disable bloom filter cache]] for indices

Disable bloom filter for indices older than 1 day:

    curator bloom --older-than 1

## [[Optimize]] (Lucene forceMerge) indices

*Optimize* is a bit of a misnomer.  It is in actuality a Lucene forceMerge operation. With time-series data in a per-day index, Lucene does a good job of keeping the number of segments low.  However, if no new data is being ingested, no further segment merging will happen.  There are some minor performance benefits from merging segments down to a smaller count, but a greater benefit when it comes to restarts [e.g. version upgrades, etc.] after a shutdown: with fewer segments to have to validate, the cluster comes back up sooner.

Optimize (Lucene forceMerge) indices older than 2 days to 2 segments per shard (the default is 2):

    curator optimize --older-than 2

Optimize (Lucene forceMerge) indices older than 2 days to 1 segment per shard:

	curator optimize --older-than 2 --max_num_segments 1

## Index [[Routing Allocation]]

You can use curator to apply routing tags to your indices.  This is useful for migrating stale indices from your heavy-duty indexing boxes to slower-hardware search boxes.  Read more [here](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/modules-cluster.html#allocation-filtering) about the `index.routing.allocation.require.*` settings.  In order for the index-level settings to work, you must also have corresponding node-level settings.

Apply setting `index.routing.allocation.require.tag=done_indexing` to indices older than 2 days:

	curator allocation --older-than 2 --rule tag=done_indexing

## Index [[Snapshot]]
Capture a snapshot of each index older than 20 days into repository REPOSITORY_NAME:

     curator snapshot --older-than 20 --repository REPOSITORY_NAME

Snapshot most recent 3 indices matching [[prefix]] `.marvel-` to REPOSITORY_NAME:

     curator snapshot --most-recent 3 --prefix .marvel- --repository REPOSITORY_NAME

Delete snapshots older than 365 days from REPOSITORY_NAME:

     curator snapshot --delete-older-than 365 --repository REPOSITORY_NAME

## [[Show]] Indices or Snapshots matching prefix

Display a list of all indices matching [[prefix]] (`logstash-` by default):

	curator show --show-indices

Display a list of all snapshots matching [[prefix]] (`logstash-` by default) in repository REPOSITORY_NAME:

	curator show --show-snapshots --repository REPOSITORY_NAME