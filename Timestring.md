# Timestring

## Summary
Timestring is the pattern used for matching the dates in indices. You can construct date strings using [python strftime formatting](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior).  This option is new in _v1.2.0_.

Typically an index name fits the pattern of [[prefix]] + [[timestring]] + [[suffix]], where prefix and suffix can be empty.

## Errata
The new `weeks` [[time-unit]] depends on the week of the year, which is signified by `%W`.  Date math will interpret weeks as beginning on Monday, according to the ISO time standard (this is how python does date math with weeks).  As a result, curator may act on indices differently than they are created by your application.  **Please do [[dry run]] testing to ensure the desired outcome before acting on your production indices.**

## Flags
* `--time-unit` The time interval between indices, e.g. `hours`, `days`, or `weeks` (default: `days`).
* `--timestring` Default depends on `--time-unit`. The default `--timestring`s for the `--time-unit`s are as follows:

Time Unit|Timestring
---------|----------
days|`%Y.%m.%d`
hours|`%Y.%m.%d.%H`
weeks|`%Y.%W`

## Example.
Delete Logstash indices older than 30 days matching the `--timestring` `%Y%m%d`:

    curator delete --older-than 30 --timestring %Y%m%d