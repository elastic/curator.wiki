# Alias

## Summary
Add indices to or remove them from aliases, based on index age.  The alias **must** already be in existence.

## Flags
```
$ curator alias --help
usage: curator alias [-h] [-p PREFIX] [--timestring TIMESTRING]
                        [-T TIME_UNIT] [--exclude-pattern EXCLUDE_PATTERN]
                        --alias ALIAS
                        [--alias-older-than ALIAS_OLDER_THAN | --unalias-older-than UNALIAS_OLDER_THAN]

optional arguments:
  -h, --help            show this help message and exit
  -p PREFIX, --prefix PREFIX
                        Prefix for the indices. Indices that do not have this
                        prefix are skipped. Default: logstash-
  --timestring TIMESTRING
                        Python strftime string to match your index definition,
                        e.g. 2014.07.15 would be %Y.%m.%d
  -T TIME_UNIT, --time-unit TIME_UNIT
                        Unit of time to reckon by: [hours|days|weeks] Default:
                        days
  --exclude-pattern EXCLUDE_PATTERN
                        Exclude indices matching provided pattern, e.g.
                        2014.06.08
  --alias ALIAS         Alias name
  --alias-older-than ALIAS_OLDER_THAN
                        Add indices older than n TIME_UNITs to alias
  --unalias-older-than UNALIAS_OLDER_THAN
                        Remove indices older than n TIME_UNITs from alias
```

## Examples

Add indices older than 30 days to alias `last_month`:

     curator alias --alias-older-than 30 --alias last_month

Remove indices older than 60 days from alias `last_month`:

     curator alias --unalias-older-than 60 --alias last_month

## Warning
There are currently no safety checks to preserve an alias.  If you remove the last index from an alias, it will likely be deleted immediately.