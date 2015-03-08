# Curator

Have time-series indices in Elasticsearch? This is the tool for you!

## Usage

Install using pip:

    pip install elasticsearch-curator

Upgrade using pip:

    pip install -U elasticsearch-curator

See `curator --help` for usage specifics.

### Defaults

The default values for the following are:

    --host localhost
    --port 9200
    --timeout 30

### Examples

These commands will use a [[sub-command]] for [[index selection]] or for
[[snapshot selection]].

#### Add/Remove indices from an [[alias]]

Add indices to `alias_name`:

     curator alias --name alias_name indices <<index selection parameters>>

Remove indices from `alias_name`:

     curator alias --name alias_name --remove indices <<index selection parameters>>

##### Warning
There are currently no safety checks to preserve an alias.  If you remove the
last index from an alias, it will be deleted immediately.

#### Shard routing [[allocation]]

Apply the `tag` value of `hdd` to matching indices:

    curator allocation --rule tag=hdd indices <<index selection parameters>>

This will append the setting `index.routing.allocation.require.tag=hdd` to
the indices specified by [[index selection]].

#### Disable [[bloom]] filter for indices

Disable bloom filter for indices older than 1:

    curator bloom --older-than 1

#### [[Close]] indices

Close matching indices:

    curator close indices <<index selection parameters>>

#### [[Delete]] indices

Delete indices:

    curator delete indices <<index selection parameters>>

Delete snapshots:

    curator delete snapshots <<snapshot selection parameters>>


Delete indices where disk space is in excess of 1024 gigabytes (1 terabyte):

    curator delete --disk-space 1024 indices <<index selection parameters>>

**Note:** Deleting snapshots by space is not possible as yet.

#### [[Open]] indices

Open matching indices:

    curator open indices <<index selection parameters>>

#### [[Optimize]] (Lucene forceMerge) indices

Optimize matching indices to 2 segments per shard (the default):

    curator optimize indices <<index selection parameters>>

Optimize matching indices older than 2 days to 1 segment per shard, and delay
120 seconds between indices:

    curator optimize --max_num_segments 1 --delay 120 indices <<index selection parameters>>

#### Change shard [[replicas]] count

Change the replica count to zero for matching indices:

    curator replicas --count 0 indices <<index selection parameters>>

#### [[Show]] indices or snapshots

Display a list of indices matching the selection parameters:

  curator show --show-indices indices <<index selection parameters>>

Display a list of snapshots in the named repository matching the selection
parameters:

  curator show --show-snapshots --repository REPOSITORY_NAME snapshots <<snapshot selection parameters>>

#### [[Snapshot]] indices

Snapshot indices matching the selection parameters to the named repository:

  curator snapshot --repository REPOSITORY_NAME indices <<index selection paramters>>

## Contributing

* fork the repo
* make changes in your fork
* add tests to cover your changes (if necessary)
* run tests to ensure coverage
* sign the [CLA](http://www.elasticsearch.org/contributor-agreement/)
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

## Versioning

There are two branches for development - `master` and `0.6`. Master branch is
used to track all the changes for Elasticsearch 1.0 and beyond whereas 0.6
tracks Elasticsearch 0.90 and the corresponding `elasticsearch-py` version.

Releases with major version 1 (1.X.Y) are to be used with Elasticsearch 1.0 and
later, 0.6 releases are meant to work with Elasticsearch 0.90.X.

## Origins

Curator was first called `clearESindices.py` [1] and was almost immediately
renamed to `logstash_index_cleaner.py` [1].  After a time it was migrated under
the [logstash](https://github.com/elasticsearch/logstash) repository as
`expire_logs`.  Soon thereafter, Jordan Sissel was hired by Elasticsearch, as
was the original author of this tool.  It became Elasticsearch Curator after
that and is now hosted at <https://github.com/elasticsearch/curator>

[1] <https://logstash.jira.com/browse/LOGSTASH-211>
