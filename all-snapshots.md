# All Snapshots

## Summary

Within [[snapshot selection]], the `--all-snapshots` flag exists to quickly
allow you to act on all snapshots in a repository.

Though this flag allows selection of all snapshots, the [[exclude]] flag,
`--exclude`, will allow you to exclude snapshots matching a pattern from the
final list.

## Flags

* `--all-snapshots` Use all snapshots in the repository.

This flag **must** come after the [[snapshot]] [[sub-command]].

## Example

Show all snapshots in the named repository:

    curator show snapshots --repository REPO_NAME --all-snapshots
