# Installation of OpenLDAP WiredTiger backend

## Install WiredTiger

download WiredTiger from [here](http://source.wiredtiger.com/)

~~~
$ ./configure --prefix=/usr/local/wiredtiger
$ make
# make install
# echo '/usr/local/wiredtiger/lib/' > /etc/ld.so.conf.d/wt.conf
# ldconfig
~~~

## Install OpenLDAP with back-wt

~~~
$ git clone git@github.com:osstech-jp/openldap.git
$ cd openldap
$ ./configure --prefix=/usr/local/openldap --enable-wt PKG_CONFIG_PATH=/usr/local/wiredtiger/lib/pkgconfig/
$ make
$ make install STRIP=""
~~~

## slapd.conf

~~~
database wt
~~
