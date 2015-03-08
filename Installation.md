# Installation

## Summary
There are a few ways to install curator.  This page covers a few of them.  If
you are trying to upgrade curator, please see [[Upgrading]].

## Installation: Recommended

The recommended installation procedure utilizes [python pip](https://pip.pypa.io/en/latest/installing.html):

    pip install elasticsearch-curator

### PIP installation of a specific version:
If you are still using Elasticsearch 0.90.x, you need to install curator version 0.6.2:

    pip install elasticsearch-curator==0.6.2

Any other version-sepecific installation will follow this basic pattern.

## Installation: PIP installation from source

Download and install [urllib3](https://pypi.python.org/pypi/urllib3)

    wget https://pypi.python.org/packages/source/u/urllib3/urllib3-1.8.3.tar.gz
    pip install urllib3-1.8.3.tar.gz

Download and install [elasticsearch-py](https://github.com/elasticsearch/elasticsearch-py/archive/master.zip)

    wget https://github.com/elasticsearch/elasticsearch-py/archive/master.zip -O elasticsearch-py.zip
    pip install elasticsearch-py.zip

Download and install
[click](https://pypi.python.org/packages/source/c/click/click-3.3.tar.gz)

    wget https://pypi.python.org/packages/source/c/click/click-3.3.tar.gz -O click-3.3.tar.gz
    pip install click-3.3.tar.gz

Download and install [curator](https://github.com/elasticsearch/curator/archive/master.zip)

    wget https://github.com/elasticsearch/curator/archive/master.zip -O elasticsearch-curator.zip
    pip install elasticsearch-curator.zip

### TBD
