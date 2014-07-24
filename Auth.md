# Authentication

## Summary
Allow simple HTTP Authentication (e.g. `user:pass`) to an Elasticsearch instance as part of the Curator flow.

## Flags
* `--auth` A username and password in the format of `username:password`.  Default value is `None`

## Example
Delete Logstash indices older than 30 days in an Elasticsearch cluster protected by a username (`user`) and password (`pass`) at the specified `host` and `port`:

    curator --host es-host --port 9443 --auth user:pass delete --older-than 30