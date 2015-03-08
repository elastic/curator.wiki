# Timestring

## Summary
Timestring is the pattern used for matching the dates in indices. You can
construct date strings using [python strftime formatting](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior).
While it is often used in conjunction with the [[time-unit]] flag, a timestring
pattern can be used to merely match indices with that pattern, rather than to
filter by date, as with [[older-than]] or [[newer-than]].

## Flags
* `--timestring` A python strftime string to match a date in one or more index
or snapshot patterns.

## Example.
Show indices older than 30 days matching the `--timestring` `%Y%m%d`:

    curator show indices --older-than 30 --time-unit days --timestring %Y%m%d
