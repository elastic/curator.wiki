# Alias

## Summary
Add indices to or remove them from aliases.  The alias **must** already be in
existence.

## Flags
```
$ curator alias --help
Usage: curator alias [OPTIONS] COMMAND [ARGS]...

  Index Aliasing

Options:
  --name TEXT  Alias name
  --remove     Remove from alias rather than add.  [default: False]
  --help       Show this message and exit.

Commands:
  indices  Index selection.

```

## Examples

Add indices to `alias_name`:

     curator alias --name alias_name indices <<index selection parameters>>

Remove indices from `alias_name`:

     curator alias --name alias_name --remove indices <<index selection parameters>>

## Warning
There are currently no safety checks to preserve an alias.  If you remove the
last index from an alias, it will be deleted immediately.
