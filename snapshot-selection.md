# Snapshot Selection

## Summary
The `snapshots` [[sub-command]] allows individual [[command]]s to obtain a list
of snapshots to act on.

## Flags
* `--newer-than` Match only snapshots newer than the given number of
"time-units." See [[newer-than]].  Requires the `--time-unit` and `--timestring`
flags.
* `--older-than` Match only snapshots older than the given number of
"time-units." See [[older-than]].  Requires the `--time-unit` and `--timestring`
flags.
* `--prefix` Match only snapshots beginning with the provided value. See
[[prefix]].
* `--suffix` Match only snapshots ending with the provided value.  See
[[suffix]].
* `--time-unit` Unit of time to reckon by, one of [hours|days|weeks|months].  
See [[time-unit]].
* `--timestring` A Python strftime string for use in matching snapshots. See
[[timestring]].
* `--regex` Include only snapshots matching the given regular expression
pattern. See [[regex]].
* `--exclude` Exclude snapshots matching the given regular expression pattern.  
This flag can be invoked multiple times. See [[exclude]].
* `--index` The name of an existing index.  This flag can be invoked multiple
times. See [[index]].
* `--all-snapshots` Use the full list of snapshots.  The resulting list will be
filtered by the `--exclude` flag(s), if any.  See [[all-snapshots]].
