# Prefix

## Incidence
The `--prefix` flag appears in [[Index Selection]] and [[Snapshot Selection]].

## Summary
Beginning with Curator v3, `--prefix` is interpreted as part of a regular
expression pattern.  This means that if you specify `--prefix l`, it will match
indices or snapshots named, _logstash_, _local_, _l-2015.03.05_, or anything
that begins with the letter _l_.  The [[suffix]] [[command]] exhibits similar
behavior, but with the pattern matching the end of the line instead.

## Flags

* `--prefix` Prefix that indices or snapshots must match.

This flag **must** appear _after_ the [[sub-command]], either
[[index selection]] or [[snapshot selection]].

## Example

Show indices beginning with the letter _l_:

     curator show indices --prefix l
