# Curator

Have time-series indices in Elasticsearch? This is the tool for you!

## Versioning

There are two branches for development - `master` and `0.6`. Master branch is
used to track all the changes for Elasticsearch 1.0 and beyond whereas 0.6
tracks Elasticsearch 0.90 and the corresponding `elasticsearch-py` version.

Releases with major version 1 (1.X.Y) are to be used with Elasticsearch 1.0 and
later, 0.6 releases are meant to work with Elasticsearch 0.90.X.

## Usage

Install using pip

    pip install elasticsearch-curator

See `curator --help` for usage specifics.

### Defaults

The default values for the following are:

    --host localhost
    --port 9200
    -t (or --timeout) 30
    -T (or --time-unit) days
    -p (or --prefix) logstash-
    --timestring (depends on --time-unit)

The alternate values for `-T` (or `--time-unit`) are `hours`, `weeks`, and `months`.  You can construct date strings using [python strftime formatting](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior).  The default `--timestring`s for these `--time-unit`s are as follows:

    days:   %Y.%m.%d
    hours:  %Y.%m.%d.%H
    weeks:  %Y.%W
    months: %Y.%m

If your values match these you do not need to include them.  The value of `prefix` should be everything before the date string, i.e. `--prefix .marvel-` would match index `.marvel-2014.05.27`, and all other indices beginning with `.marvel-` (don't forget the trailing hyphen!).

### Examples

### Add/Remove indices from an Alias

Add indices older than 30 days to alias `last_month`:

     curator alias --alias-older-than 30 --alias last_month

Remove indices older than 60 days from alias `last_month`:

     curator alias --unalias-older-than 60 --alias last_month

#### Delete indices

Delete indices older than 30 days:

    curator delete --older-than 30

Delete by space.  Keep 1024GB (1TB) of data in elasticsearch:

    curator delete --disk-space 1024

Note that when using size to determine which indices to keep, having closed
indices will cause inaccuracies since they cannot be added to the overall size.
This is only an issue if you have closed some indices that are not your oldest
ones.

#### Close indices

Close indices older than 14 days:

    curator close --older-than 14

#### Disable bloom filter for indices

Disable bloom filter for indices older than 1:

    curator bloom --older-than 1

#### Optimize (Lucene forceMerge) indices

*Optimize* is a bit of a misnomer.  It is in actuality a Lucene forceMerge operation. With time-series data in a per-day index, Lucene does a good job of keeping the number of segments low.  However, if no new data is being ingested, no further segment merging will happen.  There are some minor performance benefits from merging segments down to a smaller count, but a greater benefit when it comes to restarts [e.g. version upgrades, etc.] after a shutdown: with fewer segments to have to validate, the cluster comes back up sooner.

Optimize (Lucene forceMerge) indices older than 2 days to 2 segments per shard (the default is 2):

    curator optimize --older-than 2

Optimize (Lucene forceMerge) indices older than 2 days to 1 segment per shard:

    curator optimize --older-than 2 --max_num_segments 1
	
Please note that `--timeout` is no longer required, as in versions older than 1.1.0.  A default of 6 hours (21600 seconds) will be applied for `optimize` and `snapshot`.  Since the optimize operation can take a long time, curator may disconnect and fail to continue with further operations if the timeout is not set high enough.  This number may need to be higher, or could be reduced depending on your scenario.  The log file will tell you how long it took to perform previous operations, which you could use as a guideline.

#### Change replica count

Reduce the number of replicas on indices older than 7 days.

**WARNING:** Setting this to zero will remove the default redundancy of 1 replica per shard.  This is not recommended unless you have first created a backup/[[snapshot]] of the indices in question.

    curator replicas --older-than 7 --count 0

#### Shard/index allocation

You can use curator to apply routing tags to your indices.  This is useful for migrating stale indices from your heavy-duty indexing boxes to slower-hardware search boxes.  Read more [here](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/modules-cluster.html#allocation-filtering) about the `index.routing.allocation.require.*` settings.  In order for the index-level settings to work, you must also have corresponding node-level settings.

Apply setting `index.routing.allocation.require.tag=done_indexing` to indices older than 2 days:

	curator allocation --older-than 2 --rule tag=done_indexing

#### Snapshots

You can use curator to capture snapshots to a pre-defined repository.  To create a repository you can [use the API](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/modules-snapshots.html#_repositories), or the `es_repo_mgr` script (included with curator 1.1.0).  There are other tools available.

One snapshot will be created per index, and it will take its name from the index, e.g. an index named `logstash-2014.06.10` will yield a snapshot named `logstash-2014.06.10`.  The only index in each snapshot will be that matching index.  This means if you are trying to snapshot multiple indices, it will loop through them one at a time, and it could take a while.  **You may need to set the initial timeout to something ridiculously large** if you're just barely capturing snapshots.  Another potential solution would be to snap them incrementally by changing the `--older-than` setting.  Snapshots can also be capture by `--most-recent` count, and can be deleted with `--delete-older-than`:

Snapshot indices older than 20 days to REPOSITORY_NAME:

	curator snapshot --older-than 20 --repository REPOSITORY_NAME     

Snapshot most recent 3 indices matching [[prefix]] `.marvel-` to REPOSITORY_NAME:

     curator snapshot --most-recent 3 --prefix .marvel- --repository REPOSITORY_NAME

Delete snapshots older than 365 days from REPOSITORY_NAME:

     curator snapshot --delete-older-than 365 --repository REPOSITORY_NAME

A default of 6 hours (21600 seconds) will be applied for `optimize` and `snapshot`.  Since a snapshot can take a long time, curator may disconnect and fail to continue with further operations if the timeout is not set high enough.  This number may need to be higher, or could be reduced depending on your scenario.  The log file will tell you how long it took to perform previous operations, which you could use as a guideline.

#### Display indices and snapshots matching prefix

Display a list of all indices matching [[prefix]] (`logstash-` by default):

	curator show --show-indices

Display a list of all snapshots in REPOSITORY_NAME matching [[prefix]] (`logstash-` by default):

	curator show --show-snapshots --repository REPOSITORY_NAME

####  Other common flags

* `--dry-run` Will not actually perform actions, but will log the attempts.  Can also use `-n`.
* `--debug` Enables debug logging.  Can also use `-D`.
* `--loglevel` Specify desired log level. `INFO` by default..
* `--logfile` Path to desired log file (STDOUT by default).  Can also use `-l`.
* `--logformat` `[default|logstash]` Defaults to `default`.

### Running on CentOS

CentOS users experiencing an exception when they try to run the `curator` command, please run the `curator` command
with the full path as a workaround for now:

    python /usr/lib/python2.6/site-packages/curator/curator_script.py

The exception users see without running curator with the full path looks like this:

    [kyleprager@kpmacbookpro ~]# curator
    Traceback (most recent call last):
      File "/usr/bin/curator", line 5, in <module>
        from pkg_resources import load_entry_point
      File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 2655, in <module>
        working_set.require(__requires__)
      File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 648, in require
        needed = self.resolve(parse_requirements(requirements))
      File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 546, in resolve
        raise DistributionNotFound(req)
    pkg_resources.DistributionNotFound: elasticsearch>=1.0.0,<2.0.0

### Argument combining

Argument combining is no longer available in curator version 1.1.0.  However, command-line chaining is still available where your shell allows it.

	curator delete --older-than 30 ; curator bloom --older-than 1 ; curator close --older-than 20

## Contributing

* fork the repo
* make changes in your fork
* run tests
* send a pull request!

### Running tests

To run the test suite just run `python setup.py test`

When changing code, contributing new code or fixing a bug please make sure you
include tests in your PR (or mark it as without tests so that someone else can
pick it up to add the tests). When fixing a bug please make sure the test
actually tests the bug - it should fail without the code changes and pass after
they're applied (it can still be one commit of course).

The tests will try to connect to your local elasticsearch instance and run
integration tests against it. This will delete all the data stored there! You
can use the env variable `TEST_ES_SERVER` to point to a different instance (for
example 'otherhost:9203').

The repository tests all expect to run on a single local node.  These tests will fail if run against a cluster due to the unhappy mixup between unit tests and shared filesystems (total cleanup afterwards).  It is possible, but you would have to manually replace `/tmp/REPOSITORY_LOCATION` with a path on your shared filesystem.  This is defined in `test_curator/integration/__init__.py`

## Origins

Curator was first called `clearESindices.py` [1] and was almost immediately renamed to `logstash_index_cleaner.py` [1].  After a time it was migrated under the [logstash](https://github.com/elasticsearch/logstash) repository as `expire_logs`.  Soon thereafter, Jordan Sissel was hired by Elasticsearch, as was the original author of this tool.  It became Elasticsearch Curator after that and is now hosted at <https://github.com/elasticsearch/curator>

[1] <https://logstash.jira.com/browse/LOGSTASH-211>