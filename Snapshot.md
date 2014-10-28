# Snapshot

## Summary
This [[command]] allows you to capture snapshots of indices into a pre-existing repository.  To create a repository you can [use the API](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/modules-snapshots.html#_repositories), or the `es_repo_mgr` script (included since curator 1.1.0).  There are other tools available.

In curator v2.0, snapshots are now incremental and can support multiple indices per snapshot. Snapshotting to a named snapshot is also possible, otherwise the default snapshot name will be the snapshot prefix + a timestamp, e.g. `curator-%Y%m%d%H%M%S` (or YearMonthDayHourMinuteSecond).  The default snapshot prefix is `curator-`, but that can be overridden with the `--snapshot-prefix` flag.  With incremental snapshotting, only new data will be backed up.

Since curator v2.0, snapshot deletion is based on the time when the snapshot was made, rather than the age of the contained index.  However, **it is important to note that data that exists as part of other, existing snapshots will persist even if an older snapshot is deleted**, e.g. if `logstash-2014.08.24` is in snapshot `curator-20140824023006` and also in snapshot `curator-20140915023023`, deleting snapshot `curator-20140824023006` will not result in index `logstash-2014.08.24` being deleted from snapshot `curator-20140915023023`.

**You may need to set the initial timeout to something ridiculously large** if you're just barely capturing snapshots.  Another potential solution would be to snap them incrementally by changing the `--older-than` setting.

In some cases (notably when uploading [Elasticsearch Marvel](http://www.elasticsearch.org/overview/marvel/) indices so others can see your performance data) it may be desirable to capture the most recent indices, rather than those older than a given number of days.  This can be done with the `--most-recent` flag.

Snapshots can also be deleted from the repository with the `--delete-older-than` flag.

## Flags
```
$ curator snapshot --help
usage: curator snapshot [-h] [--timestring TIMESTRING] [--prefix PREFIX]
                        [--suffix SUFFIX] [--time-unit TIME_UNIT]
                        [--exclude-pattern EXCLUDE_PATTERN] --repository
                        REPOSITORY [--snapshot-name SNAPSHOT_NAME]
                        [--snapshot-prefix SNAPSHOT_PREFIX]
                        [--older-than OLDER_THAN | --all-indices | --most-recent MOST_RECENT | --delete-older-than DELETE_OLDER_THAN]
                        [--no_wait_for_completion] [--ignore_unavailable]
                        [--include_global_state] [--partial]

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
  --repository REPOSITORY
                        Repository name
  --snapshot-name SNAPSHOT_NAME
                        Override default name.
  --snapshot-prefix SNAPSHOT_PREFIX
                        Override default name.
  --older-than OLDER_THAN
                        Capture snapshots for indices older than n TIME_UNITs.
  --all-indices         Capture "_all" indices (Elasticsearch default).
  --most-recent MOST_RECENT
                        Capture snapshots for n most recent number of indices.
  --delete-older-than DELETE_OLDER_THAN
                        Delete snapshots older than n TIME_UNITs.
  --no_wait_for_completion
                        Do not wait until complete to return. Waits by
                        default.
  --ignore_unavailable  Ignore unavailable shards/indices. Default=False
  --include_global_state
                        Store cluster global state with snapshot. Default=True
  --partial             Do not fail if primary shard is unavailable.
                        Default=False
```
## Examples

Snapshot indices older than 20 days to REPOSITORY_NAME:

	curator snapshot --older-than 20 --repository REPOSITORY_NAME     

Snapshot most recent 3 indices matching [[prefix]] `.marvel-` to REPOSITORY_NAME:

     curator snapshot --most-recent 3 --prefix .marvel- --repository REPOSITORY_NAME

Delete snapshots older than 365 days from REPOSITORY_NAME:

     curator snapshot --delete-older-than 365 --repository REPOSITORY_NAME

### Regarding timeouts
A default of 6 hours (21600 seconds) will be applied for the `snapshot` [[command]].  Since a snapshot can take a long time, curator may disconnect and fail to continue with further operations if the timeout is not set high enough.  This number may need to be higher, or could be reduced depending on your scenario.  The log file will tell you how long it took to perform previous operations, which you could use as a guideline.

### Regarding repositories
Curator itself is completely repository agnostic.  If you've created a repository in any way, curator can make use of it.  However, it must be noted that the S3 repository type cannot be used without having the [AWS Cloud Plugin for Elasticsearch](https://github.com/elasticsearch/elasticsearch-cloud-aws#s3-repository) installed on each master and data node in your cluster.  The `es_repo_mgr` script can assist in creation of an S3 repository, but creation of the repository will fail without this plugin being installed first.

## Errata
The `--most-recent` flag only works on elements in a list, choosing the "newest" when sorted.  This means that even with regular expressions, only the elements earliest in the list will be selected, regardless of date.  For example, if I had both `logstash-2014.10.xx` and `.marvel-2014.10.xx` indices, I would only be snapping the latest `logstash-2014.10.xx` indices:
```
$ curator -n snapshot --repository TESTING --snapshot-prefix foo --most-recent 1 --prefix \*
2014-10-28 09:51:39,262 INFO      Job starting...
2014-10-28 09:51:39,263 INFO      DRY RUN MODE.  No changes will be made.
2014-10-28 09:51:39,263 INFO      Default timeout of 30 seconds is too low for command SNAPSHOT.  Overriding to 21,600 seconds (6 hours).
2014-10-28 09:51:39,274 INFO      DRY RUN: Capturing snapshots of specified indices...
2014-10-28 09:51:39,281 INFO      DRY RUN: Snapshot will capture indices: logstash-2014.10.28
2014-10-28 09:51:39,281 INFO      DRY RUN: Snapshots captured for specified indices.
2014-10-28 09:51:39,281 INFO      Done in 0:00:00.029351.
```
Even though I specify `*`, it only gets the most recent `logstash-*` index.