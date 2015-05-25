# Benchmarking OpenLDAP WiredTiger backend

## Senarios

* ADD Benchmarking

Add 10000 entry with some concurrency levels.

* SEARCH Benchmarking

Search 10000 times with random filters.
"(cn=user1)" ... "(cn=user10000)"

* BIND Benchmarking

Bind 10000 times with random dn.

cn=user1,dc=example,dc=com
...
cn=user10000,dc=example,dc=com

## Results

### ADD

![back_bdb-add](benchmark/back_bdb-add.png)

### SEARCH

### BIND

## Enviroment

### Hardware

* Model: PowerEdge R710
* CPU: Xeon X5650(12 cores)
* Memory: 50G
* Disk: SAS 15,000 RPM
