# Q: Can I delete only certain data from within indices?

## A: It's complicated

### TL;DR: No. Curator can only delete entire indices.

### Full answer:

As a thought exercise, think of Elasticsearch indices as being like databases, or tablespaces within a database.  If you had hundreds of millions of rows to delete from your database, would you run a separate `DELETE from TABLE where date<YYYY.MM.dd` to assemble hundreds of millions of individual delete operations every day, or would you partition your tables in a way that you could simply run `DROP table TABLENAME.YYYY.MM.dd`?  The strain on your database would be astronomical on the former and next to nothing on the latter.  In similar fashion, it's the same way with Elasticsearch.  While Elasticsearch _can_ technically do both methods, for use-cases with time-series data (like logging), we recommend dropping entire indices vs. the extremely I/O expensive search and delete method.  Curator was created to help fill that need.

While you could store different types within different indices (e.g. syslog-2014.05.05, apache-2015.05.06), this gets very expensive, very quickly in a totally different way.  Each shard in Elasticsearch is a Lucene index.  Each index requires a portion of the heap to exist and be kept current.  If you have 3 daily indices with 5 primary shards each, you suddenly have reduced the available heap space for shard management by a factor of 3, having gone from 5 shards to 15, _per index_, not counting multiple indexes per day.  The ways to mitigate this (if you pursue this route) include massive daily indexing boxes and using shard allocation/routing to move indices to specific members of the cluster where they can have less effect; keeping fewer days of information; having more nodes in your cluster, and so forth.

### Conclusion:
While it may be desirable to have different life-cycles for your data, sometimes it's just easier and cheaper to store everything as long as the longest life-cycle you wish to maintain.

### Post-script:
Even though it is neither recommended*, nor best practices, it is still possible to perform these search & delete operations yourself, using the API. Curator will not be modified to perform operations such as these, however.  Curator is meant to manage at the index level, rather than the data level.

\*There are reasons Elasticsearch does not recommend this, particularly for time-series data.  For more information read http://blog.mikemccandless.com/2011/02/visualizing-lucenes-segment-merges.html and watch what happens to your segments when you delete data.

----

# Q: How do I fix "Could not find a valid timestamp from the index" errors?

## A: Typically this is because the `prefix` was not set properly.  
```
  -p PREFIX, --prefix PREFIX
                        Prefix for the indices. Indices that do not have this
                        prefix are skipped. Default: logstash-
```
Note that the default prefix of `logstash-` has a trailing `-`.  The `prefix` should be every character up to the date string.

An older issue describing this is [here](https://github.com/elasticsearch/curator/issues/76).

# Q: I'm getting an exception when I try to run the `curator` command on CentOS
 
## A: Use the full path when running on CentOS
 
 CentOS users experiencing an exception when they try to run the `curator` command, please run the `curator` command
 with the full path as a workaround for now:
 
     python /usr/lib/python2.6/site-packages/curator/curator_script.py
 
 The exception users see without running curator with the full path looks like this:
 
     [kyleprager@kpmacbookpro ~]# curator
     Traceback (most recent call last):
       File "/usr/bin/curator", line 5, in <module>
         from pkg_resources import load_entry_point
       File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 2655, in <module>
         working_set.require(__requires__)
       File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 648, in require
         needed = self.resolve(parse_requirements(requirements))
       File "/usr/lib/python2.6/site-packages/pkg_resources.py", line 546, in resolve
         raise DistributionNotFound(req)
     pkg_resources.DistributionNotFound: elasticsearch>=1.0.0,<2.0.0


# Add more FAQs here...