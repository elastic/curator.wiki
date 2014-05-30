# Curation Style

## Summary

There are some use-cases where you wish to delete indices by the amount of space consumed rather than a time-based retention policy.  This flag allows you to perform [[delete]] operations *only* by space.  **No other operations can be managed by space.**

## Flags

* `-C` or `--curation-style` Can be either `time` or `space`. Default: `time`.

## Example

[[Delete]] disk space in excess of 1024 gigabytes (1 terabyte) for Logstash logs:

    curator --curation-style space --disk-space 1024