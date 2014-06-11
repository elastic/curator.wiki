# Host (and port)

## Summary

By default, curator will connect to `localhost` on port `9200`.  You can override these settings with the `--host` and `--port` flags.

## Flags

* `--host` IP address or resolvable host name or FQDN of Elasticsearch instance. Default: `localhost`.  **Note:** `-h` is reserved for [[help]] output.  You must use `--host` to properly point to an Elasticsearch host.
* `--port` Port that `--host` is listening on.  Default: `9200`

These flags **must** come before any [[command]].

## Example

Delete Logstash indices older than 30 days on host `es.example.org` on port `12345`:

    curator --host es.example.org --port 12345 delete --older-than 30