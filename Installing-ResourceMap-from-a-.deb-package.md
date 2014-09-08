This is known to work on Ubuntu 12. It doesn't work on Ubuntu 13.

* sudo apt-get update:

```
$ sudo apt-get update
```

  * Install elastic search (here we chose version 0-20.6):

```
$ wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.20.6.deb
$ sudo dpkg -i elasticsearch-0.20.6.deb
$ sudo apt-get -f install
```
  * Install postfix or another MTA:

```
$ sudo apt-get install postfix
```
  * Get the deb package for resource map (here we chose version 2.0.1) from https://bitbucket.org/instedd/resource_map/downloads:

```
$ wget https://bitbucket.org/instedd/resource_map/downloads/resourcemap_2.0.1.deb
```

  * Install the deb package:

```
$ sudo dpkg -i resourcemap_2.0.1.deb
```
  * Install dependencies:

```
$ sudo apt-get -f install
```