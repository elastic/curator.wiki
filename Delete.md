# Delete

## Delete Indices

### Summary

This is the original use-case for curator: Pruning indices older than a given number of days.

### Flags

```
$ curator delete --help
usage: curator delete [-h] [--timestring TIMESTRING] [--prefix PREFIX]
                      [--suffix SUFFIX] [--time-unit TIME_UNIT]
                      [--exclude-pattern EXCLUDE_PATTERN]
                      [--older-than OLDER_THAN | --disk-space DISK_SPACE]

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
                        Delete indices older than n TIME_UNITs
  --disk-space DISK_SPACE
                        Delete indices beyond DISK_SPACE gigabytes.
```


### Examples
Delete Logstash indices older than 30 days:

    curator delete --older-than 30

Delete disk space in excess of 1024 gigabytes (1 terabyte) for Logstash logs:

    curator delete --disk-space 1024

#### Deleting Indices By Space
This option is for those who want to retain indices based on disk consumption, rather than by a set number of days.  There are some important caveats about this.

##### Caveats

* **Elasticsearch cannot calculate the size of closed indices.** Elasticsearch does not keep tabs on how much disk-space closed indices consume.  If you close indices, your space calculations will be inaccurate.
* **Indices consume resources just by existing.** You could run into performance and/or operational snags in Elasticsearch as the count of indices climbs.
* **You need to manually calculate how much space across all nodes.** The total you give will be the sum of all space consumed across all nodes in your cluster.  If you use shard allocation to put more shards or indices on a single node, it will not affect the total space reported by the cluster, but you may still run out of space on that node.

These are only a few of the caveats.  This is still a valid use-case, especially for those running a single-node test box, however, so we include this option for your convenience.