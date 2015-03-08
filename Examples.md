# Examples

## Add/Remove indices from an [[alias]]

Add indices to `alias_name`:

     curator alias --name alias_name indices <<index selection parameters>>

Remove indices from `alias_name`:

     curator alias --name alias_name --remove indices <<index selection parameters>>

### Warning
There are currently no safety checks to preserve an alias.  If you remove the
last index from an alias, it will be deleted immediately.

## Shard routing [[allocation]]

Apply the `tag` value of `hdd` to matching indices:

    curator allocation --rule tag=hdd indices <<index selection parameters>>

This will append the setting `index.routing.allocation.require.tag=hdd` to
the indices specified by [[index selection]].

## Disable [[bloom]] filter for indices

Disable bloom filter for indices older than 1:

    curator bloom --older-than 1

## [[Close]] indices

Close matching indices:

    curator close indices <<index selection parameters>>

## [[Delete]] indices

Delete indices:

    curator delete indices <<index selection parameters>>

Delete snapshots:

    curator delete snapshots <<snapshot selection parameters>>


Delete indices where disk space is in excess of 1024 gigabytes (1 terabyte):

    curator delete --disk-space 1024 indices <<index selection parameters>>

**Note:** Deleting snapshots by space is not possible as yet.

## [[Open]] indices

Open matching indices:

    curator open indices <<index selection parameters>>

## [[Optimize]] (Lucene forceMerge) indices

Optimize matching indices to 2 segments per shard (the default):

    curator optimize indices <<index selection parameters>>

Optimize matching indices older than 2 days to 1 segment per shard, and delay
120 seconds between indices:

    curator optimize --max_num_segments 1 --delay 120 indices <<index selection parameters>>

## Change shard [[replicas]] count

Change the replica count to zero for matching indices:

    curator replicas --count 0 indices <<index selection parameters>>

## [[Show]] indices or snapshots

Display a list of indices matching the selection parameters:

  curator show --show-indices indices <<index selection parameters>>

Display a list of snapshots in the named repository matching the selection
parameters:

  curator show --show-snapshots --repository REPOSITORY_NAME snapshots <<snapshot selection parameters>>

## [[Snapshot]] indices

Snapshot indices matching the selection parameters to the named repository:

  curator snapshot --repository REPOSITORY_NAME indices <<index selection paramters>>
