# Delete Indices By Time

## Summary

This is the original use-case for curator: Pruning indices older than a given number of days.

## Flags

* `-d` or `--delete` Number of days to keep (i.e., prune indices older than this number)

## Example
Delete Logstash indices older than 30 days:

    curator --delete 30
