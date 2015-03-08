# Host (and port)

## Summary

By default, curator will connect to `localhost` on port `9200`.  You can
override these settings with the `--host` and `--port` flags.

## Flags

* `--host` IP address or resolvable host name or FQDN of Elasticsearch instance.
Default: `localhost`.
* `--port` Port that `--host` is listening on.  Default: `9200`

These flags **must** come before any [[command]].

## Example

Connect to Elasticsearch instance on host `es.example.org` on port `12345`:

    curator --host es.example.org --port 12345 <<command>> <<flags>>
