# Master-Only

## Summary
In some situations, primarily with automated deployments, it makes sense to install curator on every node.  But you wouldn't want it to _run_ on each node.  With the `--master-only` flag, this is possible.  It tests for, and will only continue running on the node that is the elected master.

## Flags
* `--master-only` Verify that the node is the elected master before continuing

These flags **must** appear before any [[command]].

## Example
Delete Logstash indices older than 30 days only if the local host is the master node

    curator --master-only delete --older-than 30