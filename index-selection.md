# Index Selection

## Summary
The `indices` [[sub-command]] allows individual [[command]]s to obtain a list
of indices to act on.

```
Options:
  --newer-than INTEGER            Include only indices newer than n time_units
  --older-than INTEGER            Include only indices older than n time_units
  --prefix TEXT                   Include only indices beginning with prefix.
  --suffix TEXT                   Include only indices ending with suffix.
  --time-unit [hours|days|weeks|months]
                                  Unit of time to reckon by
  --timestring TEXT               Python strftime string to match your index
                                  definition, e.g. 2014.07.15 would be
                                  %Y.%m.%d
  --regex TEXT                    Provide your own regex, e.g
                                  '^prefix-.*-suffix$'
  --exclude TEXT                  Exclude matching indices. Can be invoked
                                  multiple times.
  --index TEXT                    Include the provided index in the list. Can
                                  be invoked multiple times.
  --all-indices                   Do not filter indices.  Act on all indices.
  --help                          Show this message and exit.
```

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
