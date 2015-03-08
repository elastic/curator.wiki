# Dry Run

## Summary
This flag allows you to test your command-line options.  It can help you see
which indices will be caught by operations without actually performing those
operations.

**Note:** This command actually just calls [[Show]], and ends execution without
performing the command.

## Flags
* `--dry-run` Do not actually perform the action.

This flag **must** come before any specified [[command]].

## Example
Do a dry-run test of deleting indices:

     curator --dry-run delete indices <<index selection parameters>>
