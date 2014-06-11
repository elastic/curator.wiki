# Dry Run

## Summary
This flag allows you to test your command-line options.  It can help you see which indices will be caught by operations without actually performing those operations.

## Flags
* `-n` or `--dry-run` Test execution of command-line without actually performing the indicated operations.

This flag **must** come before any specified [[command]].

## Example
Do a dry-run test of deleting 30 days worth of indices

     curator --dry-run delete --older-than 30