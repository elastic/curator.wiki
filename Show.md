# Show indices and snapshots

## Summary
This command allows you to see any indices (or snapshots) matching the specified [[prefix]].

## Flags
```
$ curator show --help
usage: curator show [-h] [-p PREFIX] [--repository REPOSITORY]
                       [--show-indices | --show-snapshots]
                       [--exclude-pattern EXCLUDE_PATTERN]

optional arguments:
  -h, --help            show this help message and exit
  -p PREFIX, --prefix PREFIX
                        Prefix for the indices. Indices that do not have this
                        prefix are skipped. Default: logstash-
  --repository REPOSITORY
                        Repository name (required for --show-repositories)
  --show-indices        Show indices matching PREFIX
  --show-snapshots      Show snapshots in REPOSITORY
  --exclude-pattern EXCLUDE_PATTERN
                        Exclude indices matching provided pattern, e.g.
                        2014.06.08
```

## Examples

Display a list of all indices matching [[prefix]] (`logstash-` by default):

	curator show --show-indices

Display a list of all snapshots in REPOSITORY_NAME matching [[prefix]] (`logstash-` by default):

	curator show --show-snapshots --repository REPOSITORY_NAME