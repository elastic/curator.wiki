# Dry Run

## Summary
This flag allows you to test your command-line options.  It can help you see which indices will be caught by operations without actually performing those operations.

## Flags
* `-n` or `--dry-run` Test execution of command-line without actually performing the indicated operations.

## Example
Show the log output of the following command ([[disable bloom filter cache]] for indices older than 1 day, [[optimize]] indices older than 2 days, [[close]] indices older than 15 days, and [[delete]] indices older than 30 days) but do not actually perform the operations:

    curator -t 3600 -b 1 -o 2 -c 15 -d 30 -n

### Sample output

```
2014-06-02T11:32:28.353 INFO                        main:333  Job starting...
2014-06-02T11:32:28.354 INFO                   _new_conn:202  Starting new HTTP connection (1): localhost
2014-06-02T11:32:28.357 INFO         log_request_success:49   GET http://localhost:9200/ [status:200 request:0.003s]
2014-06-02T11:32:28.358 INFO                        main:359  Deleting indices older than 30 days...
2014-06-02T11:32:28.360 INFO         log_request_success:49   GET http://localhost:9200/logstash-*/_settings?expand_wildcards=closed [status:200 request:0.002s]
2014-06-02T11:32:28.436 INFO        find_expired_indices:209  logstash-2014.05.27 is 24 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.436 INFO        find_expired_indices:209  logstash-2014.05.28 is 25 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.436 INFO        find_expired_indices:209  logstash-2014.05.29 is 26 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.437 INFO        find_expired_indices:209  logstash-2014.05.30 is 27 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.437 INFO        find_expired_indices:209  logstash-2014.05.31 is 28 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.437 INFO        find_expired_indices:209  logstash-2014.06.01 is 29 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.437 INFO        find_expired_indices:209  logstash-2014.06.02 is 30 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.438 INFO                  index_loop:309  DELETE index operations completed.
2014-06-02T11:32:28.438 INFO                        main:364  Closing indices older than 15 days...
2014-06-02T11:32:28.440 INFO         log_request_success:49   GET http://localhost:9200/logstash-*/_settings?expand_wildcards=closed [status:200 request:0.002s]
2014-06-02T11:32:28.441 INFO        find_expired_indices:209  logstash-2014.05.27 is 9 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.441 INFO        find_expired_indices:209  logstash-2014.05.28 is 10 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.441 INFO        find_expired_indices:209  logstash-2014.05.29 is 11 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.441 INFO        find_expired_indices:209  logstash-2014.05.30 is 12 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.442 INFO        find_expired_indices:209  logstash-2014.05.31 is 13 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.442 INFO        find_expired_indices:209  logstash-2014.06.01 is 14 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.442 INFO        find_expired_indices:209  logstash-2014.06.02 is 15 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.442 INFO                  index_loop:309  CLOSE index operations completed.
2014-06-02T11:32:28.442 INFO                        main:369  Disabling bloom filter on indices older than 1 days...
2014-06-02T11:32:28.444 INFO         log_request_success:49   GET http://localhost:9200/logstash-*/_settings?expand_wildcards=closed [status:200 request:0.002s]
2014-06-02T11:32:28.445 INFO                  index_loop:291  Would have attempted disabling bloom filter for index logstash-2014.05.27 because it is 5 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.445 INFO                  index_loop:291  Would have attempted disabling bloom filter for index logstash-2014.05.28 because it is 4 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.445 INFO                  index_loop:291  Would have attempted disabling bloom filter for index logstash-2014.05.29 because it is 3 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.445 INFO                  index_loop:291  Would have attempted disabling bloom filter for index logstash-2014.05.30 because it is 2 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.446 INFO                  index_loop:291  Would have attempted disabling bloom filter for index logstash-2014.05.31 because it is 1 day, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.446 INFO        find_expired_indices:209  logstash-2014.06.01 is 0:00:00 above the cutoff.
2014-06-02T11:32:28.446 INFO        find_expired_indices:209  logstash-2014.06.02 is 1 day, 0:00:00 above the cutoff.
2014-06-02T11:32:28.446 INFO                  index_loop:309  DISABLE BLOOM FILTER FOR index operations completed.
2014-06-02T11:32:28.446 INFO                        main:374  Optimizing indices older than 2 days...
2014-06-02T11:32:28.448 INFO         log_request_success:49   GET http://localhost:9200/logstash-*/_settings?expand_wildcards=closed [status:200 request:0.002s]
2014-06-02T11:32:28.449 INFO                  index_loop:291  Would have attempted optimizing index logstash-2014.05.27 because it is 4 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.449 INFO                  index_loop:291  Would have attempted optimizing index logstash-2014.05.28 because it is 3 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.449 INFO                  index_loop:291  Would have attempted optimizing index logstash-2014.05.29 because it is 2 days, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.450 INFO                  index_loop:291  Would have attempted optimizing index logstash-2014.05.30 because it is 1 day, 0:00:00 older than the calculated cutoff.
2014-06-02T11:32:28.450 INFO        find_expired_indices:209  logstash-2014.05.31 is 0:00:00 above the cutoff.
2014-06-02T11:32:28.450 INFO        find_expired_indices:209  logstash-2014.06.01 is 1 day, 0:00:00 above the cutoff.
2014-06-02T11:32:28.450 INFO        find_expired_indices:209  logstash-2014.06.02 is 2 days, 0:00:00 above the cutoff.
2014-06-02T11:32:28.450 INFO                  index_loop:309  OPTIMIZE index operations completed.
```

Note that it says **Would have attempted**.  This is what the `--dry-run` flag does.
