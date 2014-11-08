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
     
### Running on CentOS

CentOS users experiencing an exception when they try to run the `curator` command, please run the `curator` command
with the full path as a workaround for now:

    python /usr/lib/python2.6/site-packages/curator/curator_script.py

The exception users see without running `curator` with the full path looks like this:

    [kyleprager@kpmacbookpro ~]# curator
    Traceback (most recent call last):
      File "/usr/bin/curator", line 5, in <module>
        from pkg_resources import load_entry_point
      File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 2655, in <module>
        working_set.require(__requires__)
      File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 648, in require
        needed = self.resolve(parse_requirements(requirements))
      File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 546, in resolve
        raise DistributionNotFound(req)
    pkg_resources.DistributionNotFound: elasticsearch>=1.0.0,<2.0.0
