# Suffix

## Incidence
The `--suffix` flag appears in [[Index Selection]] and [[Snapshot Selection]].

## Summary
Beginning with Curator v3, `--suffix` is interpreted as part of a regular
expression pattern.  This means that if you specify `--suffix -prod`, it will
match indices or snapshots named, _na-prod_, _local-prod_, _2015.03.05-prod_, or
anything that ends with _-prod_.  The [[prefix]] [[command]] exhibits similar
behavior, but with the pattern matching the beginning of the line instead.

## Flags

* `--suffix` Suffix that indices or snapshots must match.

This flag **must** appear _after_ the [[sub-command]], either
[[index selection]] or [[snapshot selection]].

## Example

Show indices ending with _-prod_:

     curator show indices --suffix -prod
