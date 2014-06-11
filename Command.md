# Command

## Summary

A command for curator can be one of the following:

* `alias` [[Alias]] (and unalias)
* `allocation` [[Routing Allocation]] (Shard and Index-level routing)
* `bloom` [[Disable Bloom Filter Cache]]
* `close` [[Close]] indices
* `delete` [[Delete]] indices
* `optimize` [[Optimize]] indices
* `show` [[Show]] indices and snapshots
* `snapshot` [[Snapshot]]

## Example

To get the help output of a given command, run `curator COMMAND --help`, e.g.

     curator optimize --help