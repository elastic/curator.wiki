# Show indices and snapshots

## Summary
This command allows you to see any indices (or snapshots) matching
[[index selection]] or [[snapshot selection]].

## Flags
```
$ curator show [OPTIONS] COMMAND [ARGS]...

  Show indices or snapshots

Options:
  --help  Show this message and exit.

Commands:
  indices    Index selection.
  snapshots  Snapshot selection.
```

## Examples

Display a list of indices matching the selection parameters:

	curator show --show-indices indices <<index selection parameters>>

Display a list of snapshots in the named repository matching the selection
parameters:

	curator show --show-snapshots --repository REPOSITORY_NAME snapshots <<snapshot selection parameters>>
