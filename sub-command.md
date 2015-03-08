# Sub-Commands

## Summary
The [Click API](http://click.pocoo.org/3/) is used to form the command-line
for Curator.  Click allows Curator to have nested commands.  In this way, a
command-line structure can be built which allows multiple commands to all make
use of the same sub-command.

Available sub-commands are `indices` for [[index selection]], and `snapshots`
for [[snapshot selection]].

## Examples
Use the `indices` sub-command to show indices:

    curator show indices <<index selection parameters>>

Use the `snapshots` sub-command to show snapshots:

        curator show snapshots <<snapshot selection parameters>>
