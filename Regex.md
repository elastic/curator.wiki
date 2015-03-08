# Regex

## Summary
Include only indices or snapshots matching the provided pattern.

## Flags
* `--regex` A regular expression pattern.

## Examples

Show only indices beginning with log and ending with prod:

    curator show indices --regex '^log.*prod$'
