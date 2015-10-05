# Benchmarking OpenLDAP WiredTiger backend

## Scenarios

### LDAP ADD Benchmarking

Add 10000 entries with some concurrency levels.

### LDAP SEARCH Benchmarking

Search 100000 times with random filters.

filter range:

"(cn=user1)"
...
"(cn=user10000)"

### LDAP BIND Benchmarking

Bind 100000 times with random dn.

dn range:

cn=user1,dc=example,dc=com
...
cn=user10000,dc=example,dc=com

## Results

### LDAP ADD Throughput

![add](back_wt-benchmark/add.png)

| Concurrency |  back-wt | back-bdb | back-bdb |
| ----------- | --------:| --------:| --------:|
| 1           | 0        | 0        | 0        |
| 2           | 0        | 0        | 0        |
| 4           | 0        | 0        | 0        |
| 8           | 0        | 0        | 0        |
| 16          | 0        | 0        | 0        |
| 32          | 0        | 0        | 0        |
| 64          | 0        | 0        | 0        |
| 128         | 0        | 0        | 0        |
| 256         | 0        | 0        | 0        |
| 512         | 0        | 0        | 0        |


### LDAP SEARCH Throughput
![search](back_wt-benchmark/search.png)

| Concurrency |  back-wt | back-bdb | back-bdb |
| ----------- | --------:| --------:| --------:|
| 1           | 0        | 0        | 0        |
| 2           | 0        | 0        | 0        |
| 4           | 0        | 0        | 0        |
| 8           | 0        | 0        | 0        |
| 16          | 0        | 0        | 0        |
| 32          | 0        | 0        | 0        |
| 64          | 0        | 0        | 0        |
| 128         | 0        | 0        | 0        |
| 256         | 0        | 0        | 0        |
| 512         | 0        | 0        | 0        |


### LDAP BIND Throughput
![bind](back_wt-benchmark/bind.png)

| Concurrency |  back-wt | back-bdb | back-bdb |
| ----------- | --------:| --------:| --------:|
| 1           | 0        | 0        | 0        |
| 2           | 0        | 0        | 0        |
| 4           | 0        | 0        | 0        |
| 8           | 0        | 0        | 0        |
| 16          | 0        | 0        | 0        |
| 32          | 0        | 0        | 0        |
| 64          | 0        | 0        | 0        |
| 128         | 0        | 0        | 0        |
| 256         | 0        | 0        | 0        |
| 512         | 0        | 0        | 0        |

## Enviroment

### Hardware

* Model: PowerEdge R710
* CPU: Xeon X5650(12 cores)
* Memory: 50G
* Disk: SAS 15,000 RPM

### Software Version
* OpenLDAP 2.4.40 with back-wt patch
* BerkeleyDB 5.3.28
* WiredTiger 2.5

### Benchmarking tool

* [lb](https://github.com/hamano/lb)

### Configration

* common settings in slapd.conf

~~~
loglevel 0
threads 512
sockbuf_max_incoming    4194303

index   objectClass pres,eq
index   cn          pres,eq
~~~

* setting for back-wt
~~~

database wt
wtconfig session_max=522
wtconfig cache_size=1000M
wtconfig log=(enabled)
wtconfig transaction_sync=(enabled=true)
~~~

modify following setting for nosync benchmarking

~~~
-wtconfig transaction_sync=(enabled=true)
+wtconfig transaction_sync=(enabled=false)
~~~

* settings for back-bdb

~~~
database bdb
cachesize 100000
idlcachesize 300000

dbconfig set_cachesize 1 0 1
dbconfig set_lg_bsize 10485760
dbconfig set_lk_max_objects 5000
dbconfig set_lk_max_locks 5000
dbconfig set_lk_max_lockers 5000

~~~

add following setting for nosync benchmarking

~~~
dbnosync
~~~

* settings for back-mdb

~~~
maxsize 1073741824
~~~

add following setting for nosync benchmarking

~~~
dbnosync
~~~

