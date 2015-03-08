# Index Selection

## Summary
The `indices` [[sub-command]] allows individual [[command]]s to obtain a list
of indices to act on.

## Flags
* `--newer-than` Match only indices newer than the given number of "time-units."
See [[newer-than]].  Requires the `--time-unit` and `--timestring` flags.
* `--older-than` Match only indices older than the given number of "time-units."
See [[older-than]].  Requires the `--time-unit` and `--timestring` flags.
* `--prefix` Match only indices beginning with the provided value. See
[[prefix]].
* `--suffix` Match only indices ending with the provided value.  See [[suffix]].
* `--time-unit` Unit of time to reckon by, one of [hours|days|weeks|months].  
See [[time-unit]].
* `--timestring` A Python strftime string for use in matching indices. See
[[timestring]].
* `--regex` Include only indices matching the given regular expression pattern.  
See [[regex]].
* `--exclude` Exclude indices matching the given regular expression pattern.  
This flag can be invoked multiple times. See [[exclude]].
* `--index` The name of an existing index.  This flag can be invoked multiple
times. See [[index]].
* `--all-indices` Use the full list of indices.  The resulting list will be
filtered by the `--exclude` flag(s), if any.  See [[all-indices]].
