# Help

## Summary
Show the command-line arguments available.

## Flags
* `-h` or `--help` Note the `-h` is help and not [[host]].

## Example
Show the curator help output:

    curator --help

The output of the help command:

```
$ curator --help
usage: curator.py [-h] [-v] [--host HOST] [--url_prefix URL_PREFIX]
                  [--port PORT] [--ssl] [-t TIMEOUT] [--master-only] [-n] [-D]
                  [--loglevel LOG_LEVEL] [-l LOG_FILE]
                  {alias,allocation,bloom,close,delete,optimize,show,snapshot}
                  ...

Curator for Elasticsearch indices. See
http://github.com/elasticsearch/curator/wiki

optional arguments:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  --host HOST           Elasticsearch host. Default: localhost
  --url_prefix URL_PREFIX
                        Elasticsearch http url prefix. Default: none
  --port PORT           Elasticsearch port. Default: 9200
  --ssl                 Connect to Elasticsearch through SSL. Default: false
  -t TIMEOUT, --timeout TIMEOUT
                        Connection timeout in seconds. Default: 30
  --master-only         Verify that the node is the elected master before
                        continuing
  -n, --dry-run         If true, does not perform any changes to the
                        Elasticsearch indices.
  -D, --debug           Debug mode
  --loglevel LOG_LEVEL  Log level
  -l LOG_FILE, --logfile LOG_FILE
                        log file

Commands:
  Select one of the following commands:

  {alias,allocation,bloom,close,delete,optimize,show,snapshot}
                        Run: curator/curator.py COMMAND --help for command-
                        specific help.
    alias               Aliasing operations
    allocation          Apply required index routing allocation rule
    bloom               Disable bloom filter cache for indices
    close               Close indices
    delete              Delete indices
    optimize            Optimize indices
    show                Show indices or snapshots
    snapshot            Take snapshots of indices (Backup)
```