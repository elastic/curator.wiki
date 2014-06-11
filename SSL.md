# SSL

## Summary
In some cases you may be obliged to connect to your Elasticsearch cluster through a proxy of some kind. If this proxy is protected by SSL, you must use the `--ssl` flag.

## Flags
* `--ssl` (Set `use_ssl` to True)
* `--host` If the URL is not available at the default [[host]] `localhost`, the correct host must be specified here.
* `--port` If the target host is not listening on the default [[port]] of 9200, the correct port must be specified here. In this case, likely port `443`.

These flags **must** appear before any [[command]].

## Example
Delete Logstash indices older than 30 days for a cluster at `https://example.com/`

    curator --host example.com --port 443 --ssl delete --older-than 30