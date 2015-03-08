# Index and Snapshot

## Summary

### Index

Add an index (or indices) by name at the command-line.  Indices added with the
`--index` flag _will not_ be filtered by any of the other index selection flags.
The index _must_ exist.  This flag can be used in lieu of filtering from the
list of all indices.  This flag appears within [[index-selection]]. This flag
can be invoked multiple times.

### Snapshot

Add an snapshot (or snapshots) by name at the command-line.  Indices added with
the `--snapshot` flag _will not_ be filtered by any of the other index selection
flags. The snapshot _must_ exist.  This flag can be used in lieu of filtering
from the list of all snapshots.  This flag appears within
[[snapshot-selection]]. This flag can be invoked multiple times.

## Flags
* `--index` Include the named index in the list. Can be invoked multiple times.
* `--snapshot` Include the named snapshot in the list. Can be invoked multiple
times.

## Examples

Include `index_name` as one of the indices to be shown in addition to the
provided criteria:

    curator show indices --prefix logstash --index index_name

Delete only indices `index1` and `index2`:

    curator delete indices --index index1 --index index2
