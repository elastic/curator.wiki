# Combining Arguments

## Summary
Because of the [[order of operations]], you can combine multiple operations into a single command-line

## Example
This line will [[close]] all indices older than 5 days, [[disable bloom filter cache]] for indices older than 1 day, [[optimize]] indices older than 1 day, and [[delete]] indices older than 6 days.  However, it will process them in the [[order of operations]], i.e. delete, close, disable bloom filters, then optimize.

	curator --host my-elasticsearch --timeout 3600 -c 5 -b 1 -o 1 -d 6 -l /usr/local/var/log/curator.log


