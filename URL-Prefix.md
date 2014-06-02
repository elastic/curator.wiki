# URL Prefix

## Summary
In some cases you may be obliged to connect to your Elasticsearch cluster through a proxy of some kind.  There may be a URL prefix before the API URI items, e.g. `http://example.com/elasticsearch/` as opposed to `http://localhost:9200`.  In such a case, the `--url_prefix` flag is necessary.  If the target URL is not running on port 9200, use of the [[port]] flag may also be necessary.

## Flags
* `--url_prefix` Elasticsearch http url prefix. Default: none
* `--host` If the URL is not available at the default [[host]] `localhost`, the correct host must be specified here.
* `--port` If the target host is not listening on the default [[port]] of 9200, the correct port must be specified here.

## Example
Delete Logstash indices older than 30 days for a cluster at `http://example.com/elasticsearch`:

    curator --host example.com --port 80 --url_prefix elasticsearch --delete 30