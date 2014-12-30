# Change replica count

## Summary

This [[command]] allows you to alter the number of replicas (per shard) for indices matching the specified criteria.  This is useful if you would like to reduce your per node shard count.

**WARNING:** Setting this to zero will remove the default redundancy of 1 replica per shard. This is not recommended unless you have first created a backup/snapshot of the indices in question.

## Flags

```
$ curator replicas --help
usage: curator_script.py replicas [-h] [--timestring TIMESTRING]
                                  [--prefix PREFIX] [--suffix SUFFIX]
                                  [--time-unit TIME_UNIT]
                                  [--exclude-pattern EXCLUDE_PATTERN]
                                  --older-than OLDER_THAN --count REPLICAS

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
                        Change replica count for indices older than n
                        TIME_UNITs
  --count REPLICAS      Number of replicas the indices should have
```

## Example

Change the replica count to zero for Logstash indices older than 1 day:

    curator replicas --older-than 1 --count 0