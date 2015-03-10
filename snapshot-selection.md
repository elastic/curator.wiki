# Snapshot Selection

## Summary
The `snapshots` [[sub-command]] allows individual [[command]]s to obtain a list
of snapshots to act on.

```
Options:
  --newer-than INTEGER            Include only snapshots newer than n
                                  time_units
  --older-than INTEGER            Include only snapshots older than n
                                  time_units
  --prefix TEXT                   Include only snapshots beginning with
                                  prefix.
  --suffix TEXT                   Include only snapshots ending with suffix.
  --time-unit [hours|days|weeks|months]
                                  Unit of time to reckon by
  --timestring TEXT               Python strftime string to match your
                                  snapshot's definition, e.g. 20140715020304
                                  would be %Y%m%d%H%M%S
  --regex TEXT                    Provide your own regex, e.g
                                  '^prefix-.*-suffix$'
  --exclude TEXT                  Exclude matching snapshots. Can be invoked
                                  multiple times.
  --snapshot TEXT                 Include the provided snapshot in the list.
                                  Can be invoked multiple times.
  --all-snapshots                 Do not filter snapshots.  Act on all
                                  snapshots.
  --repository TEXT               Repository name.
  --help                          Show this message and exit.
```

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
