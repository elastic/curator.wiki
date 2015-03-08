# SSL

## Summary
If access to your Elasticsearch instances is protected by SSL encryption, you
must use the `--use_ssl` flag.

## Flags
* `--use_ssl` (Set `use_ssl` to True)
* `--host` If the URL is not available at the default [[host]] `localhost`, the
correct host must be specified here.
* `--port` If the target host is not listening on the default [[port]] of 9200,
the correct port must be specified here. In this case, likely port `443`.

These flags **must** appear before any [[command]].

## Example
Connect to a cluster at `https://example.com/` via ssl:

    curator --host example.com --port 443 --use_ssl <<command>> <<flags>>
