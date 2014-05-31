# Disable Bloom Filter Cache

## Summary
From the [Elasticsearch Bloom Filter Posting Format documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-codec.html#bloom-postings)
> It can sometime make sense to disable bloom filters. For instance, if you are logging into an index per day, and you have thousands of indices, the bloom filters can take up a sizable amount of memory. For most queries you are only interested in recent indices, so you don’t mind CRUD operations on older indices taking slightly longer.
> 
> In these cases you can disable loading of the bloom filter on a per-index basis by updating the index settings

This setting is especially relevant to Logstash and Marvel use-cases.  The `--bloom` flag allows you to disable the bloom filter cache for indices older than the specified number of days.

## Flags

* `-b` or `--bloom` Disable the bloom filter cache for indices older than the specified number of days.

## Example

Disable the bloom filter for Logstash indices older than 1 day:

    curator --bloom 1