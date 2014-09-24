# Index Routing and Allocation

## Summary
From the [Elasticsearch Shard Allocation Filtering Documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-allocation.html#shard-allocation-filtering):
> Allows to control the allocation of indices on nodes based on include/exclude filters. The filters can be set both on the index level and on the cluster level. Lets start with an example of setting it on the cluster level:
>
> Lets say we have 4 nodes, each has specific attribute called `tag` associated with it (the name of the attribute can be any name). Each node has a specific value associated with `tag`. Node 1 has a setting `node.tag: value1`, Node 2 a setting of `node.tag: value2`, and so on.
>
> We can create an index that will only deploy on nodes that have tag set to value1 and value2 by setting index.routing.allocation.include.tag to value1,value2. For example:

> ```
curl -XPUT localhost:9200/test/_settings -d '{
    "index.routing.allocation.include.tag" : "value1,value2"
}'
```
>
> On the other hand, we can create an index that will be deployed on all nodes except for nodes with a `tag` of value `value3` by setting `index.routing.allocation.exclude.tag` to `value3`. For example:

> ```
curl -XPUT localhost:9200/test/_settings -d '{
    "index.routing.allocation.exclude.tag" : "value3"
}'
```
>
> `index.routing.allocation.require.*` can be used to specify a number of rules, all of which MUST match in order for a shard to be allocated to a node.

It is this last method, `index.routing.allocation.require.*`, that Curator uses to force routing.  Curator does not use `include` or `exclude` tagging.

## Use-case
You may be wondering why this is useful.  Imagine that you have a tiered Elasticsearch cluster, with indexing happening on nodes with SSDs, and longer-term storage on nodes with traditional spinning hard disks.  Using routing allocation, you can do indexing on the SSD nodes, then after a few days use curator to shift them to change the routing allocation tags to re-allocate them onto the slower storage nodes.

## Extra configuration needed
You can assign tags to your indices with Curator, but no allocation will occur unless you have the tags set in each node's `elasticsearch.yml`, e.g.

SSD nodes:

    node.tag: ssd

Spinning disk nodes:

    node.tag: hdd

These tags can be anything.  You could use `fast` and `slow` if you wanted. `tag` is only the example provided here. You can use other descriptive markers, e.g.

    node.disk_type: ssd

or

    node.disk_type: hdd

In like fashion, you would need to guarantee that new indexes are tagged with the appropriate markers, e.g. `tag` and `ssd`.  This should be handled with an Elasticsearch mapping template.  Logstash comes with one by default, but it has no routing tags.  You can use that template as a guide and add the appropriate tags.

## Flags

```
$ curator allocation --help
usage: curator allocation [-h] [--timestring TIMESTRING] [--prefix PREFIX]
                          [--suffix SUFFIX] [--time-unit TIME_UNIT]
                          [--exclude-pattern EXCLUDE_PATTERN] --older-than
                          OLDER_THAN --rule RULE

optional arguments:
  -h, --help            show this help message and exit
  --timestring TIMESTRING
                        Python strftime string to match your index definition,
                        e.g. 2014.07.15 would be %Y.%m.%d
  --prefix PREFIX       Define a prefix. Index name = PREFIX + TIMESTRING +
                        SUFFIX. Default: logstash-
  --suffix SUFFIX       Define a suffix. Index name = PREFIX + TIMESTRING +
                        SUFFIX. Default: Empty
  --time-unit TIME_UNIT
                        Unit of time to reckon by: [hours|days|weeks|months]
                        Default: days
  --exclude-pattern EXCLUDE_PATTERN
                        Exclude indices matching provided pattern, e.g.
                        2014.06.08
  --older-than OLDER_THAN
                        Apply rule to indices older than n TIME_UNITs
  --rule RULE           Routing allocation rule to apply, e.g. tag=ssd
```

## Example
Apply the `tag` value of `hdd` to Logstash indices older than 2 days:

    curator allocation --older-than 2 --rule tag=hdd

This will append the setting `index.routing.allocation.require.tag=hdd` to indices older than 2 days.