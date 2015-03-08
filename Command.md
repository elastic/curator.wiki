# Command

## Summary

A command for curator can be one of the following:

* `alias` [[Alias]] (and unalias)
* `allocation` [[Routing Allocation]] (Shard and Index-level routing)
* `bloom` [[Disable Bloom Filter Cache]]
* `close` [[Close]] indices
* `delete` [[Delete]] indices
* `open` [[Open]] indices
* `optimize` [[Optimize]] indices
* `replicas` Change the number of indices shard [[Replicas]]
* `show` [[Show]] indices or snapshots
* `snapshot` [[Snapshot]] indices (Backup)

### Sub-Commands

Each of the aforementioned commands will use a sub-command to select indices or
snapshots for the command.

* `indices` [[Index Selection]]
* `snapshots` [[Snapshot Selection]]

## Example

To get the help output of a given command, run `curator COMMAND --help`:

     curator optimize --help
