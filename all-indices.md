# All Indices

## Summary

Within [[index selection]], the `--all-indices` flag exists to quickly allow you
to act on all indices in a cluster.

Though this flag allows selection of all indices, the [[exclude]] flag,
`--exclude`, will allow you to exclude indices matching a pattern from the final
list.

**Note:** For [[delete]] operations, all Kibana indices (.kibana, kibana-int,
.marvel-kibana) will be filtered to prevent accidental deletion.  If you wish
to delete one of these indices, please use the [[index]] flag, `--index` to
manually supply an index name.

## Flags

* `--all-indices` Use all indices in the cluster.

This flag **must** come after the [[indices]] [[sub-command]].

## Example

Show all indices:

    curator show indices --all-indices
