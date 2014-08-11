# Snapshot

## Summary
This [[command]] allows you to capture snapshots of indices into a pre-existing repository.  To create a repository you can [use the API](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/modules-snapshots.html#_repositories), or the `es_repo_mgr` script (included since curator 1.1.0).  There are other tools available.

One snapshot will be created per index, and it will take its name from the index, e.g. an index named `logstash-2014.06.10` will yield a snapshot named `logstash-2014.06.10`.  The only index in each snapshot will be that matching index.  This means if you are trying to snapshot multiple indices, it will loop through them one at a time, and it could take a while.  **You may need to set the initial timeout to something ridiculously large** if you're just barely capturing snapshots.  Another potential solution would be to snap them incrementally by changing the `--older-than` setting.

In some cases (notably when uploading [Elasticsearch Marvel](http://www.elasticsearch.org/overview/marvel/) indices so others can see your performance data) it may be desirable to capture the most recent indices, rather than those older than a given number of days.  This can be done with the `--most-recent` flag.

Snapshots can also be deleted from the repository with the `--delete-older-than` flag.

## Flags
```
$ curator snapshot --help
usage: curator snapshot [-h] [-p PREFIX] [--timestring TIMESTRING]
                           [-T TIME_UNIT] [--exclude-pattern EXCLUDE_PATTERN]
                           --repository REPOSITORY
                           [--older-than OLDER_THAN | --most-recent MOST_RECENT | --delete-older-than DELETE_OLDER_THAN]
                           [--no_wait_for_completion] [--ignore_unavailable]
                           [--include_global_state] [--partial]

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
  --exclude-pattern EXCLUDE_PATTERN
                        Exclude indices matching provided pattern, e.g.
                        2014.06.08
  --repository REPOSITORY
                        Repository name
  --older-than OLDER_THAN
                        Capture snapshots for indices older than n TIME_UNITs.
  --most-recent MOST_RECENT
                        Capture snapshots for n most recent number of indices.
  --delete-older-than DELETE_OLDER_THAN
                        Delete snapshots older than n TIME_UNITs.
  --no_wait_for_completion
                        Do not wait until complete to return. Waits by
                        default.
  --ignore_unavailable  Ignore unavailable shards/indices. Default=False
  --include_global_state
                        Store cluster global state with snapshot.
                        Default=False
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