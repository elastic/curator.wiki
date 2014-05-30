# Delete

## Delete Indices By Time

### Summary

This is the original use-case for curator: Pruning indices older than a given number of days.

### Flags

* `-d` or `--delete` Number of days to keep (i.e., prune indices older than this number)

### Example
Delete Logstash indices older than 30 days:

    curator --delete 30

## Delete Indices By Space

### Summary

This option is for those who want to retain indices based on disk consumption, rather than by a set number of days.  There are some important caveats about this.

#### Caveats

* **Closed indices are ignored.** Elasticsearch does not keep tabs on how much disk-space closed indices consume.  If you close indices, your space calculations will be inaccurate.
* **Indices consume resources just by existing.** You could run into performance and/or operational snags in Elasticsearch as the count of indices climbs.
* **You need to manually calculate how much space across all nodes.** The total you give will be the sum of all space consumed across all nodes in your cluster.  If you use shard allocation to put more shards or indices on a single node, it will not affect the total space reported by the cluster, but you may still run out of space on that node.

These are only a few of the caveats.  This is still a valid use-case, especially for those running a single-node test box, however, so we include this option for your convenience.

### Flags

* `-C` or `--curation-style` The [[Curation-Style]] used for this operation must be `space`. Default: `time`.
* `-g` or `--disk-space` Amount of disk space to keep in gigabytes.

### Example

Delete disk space in excess of 1024 gigabytes (1 terabyte) for Logstash logs:

    curator --curation-style space --disk-space 1024

