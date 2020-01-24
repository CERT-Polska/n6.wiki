   * [Installation Guide](#installation-guide)
      * [RabbitMQ Installation](#rabbitmq-installation)
      * [MariaDB Installation](#mariadb-installation)
         * [[ERROR] TokuDB is not initialized because jemalloc is not loaded](#error-tokudb-is-not-initialized-because-jemalloc-is-not-loaded)
         * [Init database directory](#init-database-directory)
      * [MongoDB Instalation](#mongodb-instalation)
      * [Apache Installation](#apache-installation)
      * [N6 Installation](#n6-installation)
         * [Debian packages installation](#debian-packages-installation)
         * [Create user <em>Dataman</em>](#create-user-dataman)
         * [Installation N6 modules](#installation-n6-modules)
            * [<em>Virtualenv</em> initialization](#virtualenv-initialization)
            * [Installation <em>n6</em> modules](#installation-n6-modules-1)
               * [[ERROR] Python package installation mysql-python failed](#error-python-package-installation-mysql-python-failed)
         * [Certificates](#certificates)
         * [Configuration](#configuration)
            * [Logging](#logging)
            * [Enricher](#enricher)
            * [N6 Configuration for RabbitMQ](#n6-configuration-for-rabbitmq)
         * [N6 Configuration for MysqlDB](#n6-configuration-for-mysqldb)
         * [Create User Certificates](#create-user-certificates)
         * [N6 Configuration for MongoDB](#n6-configuration-for-mongodb)
         * [N6 Configuration for Apache](#n6-configuration-for-apache)
         * [<em>n6</em> REST API](#n6-rest-api)
         * [<em>n6</em> Portal](#n6-portal)
         * [<em>n6</em> Admin Panel](#n6-admin-panel)
         * [Supervisor](#supervisor)
         * [Working with the <em>n6</em> pipeline](#working-with-the-n6-pipeline)



# Installation Guide


*n6* (Network Security Incident eXchange) is a system to collect, manage and distribute security information on a large scale.
To work, *n6* needs installed rabbitmq-server, mariadb with tokudb engine,
mongodb. First steps begin with installation those components. If you have
already installed, you can pass `installation` sections and start with chapter `N6 Installation`.  

This installation guide assumes you use **Linux Debian 10 (buster)**, with an
ordinary non-root _dataman_ user account created (there is section below how to create user _dataman_).


## RabbitMQ Installation

RabbitMQ is open source message broker software (sometimes called message-oriented middleware) that implements the Advanced Message Queuing Protocol (AMQP). RabbitMQ is responsible for communication between most of the components of *n6*.

```text
# apt-get install gnupg2 apt-transport-https curl
# curl https://dl.bintray.com/rabbitmq/Keys/rabbitmq-release-signing-key.asc | apt-key add -
# echo "deb https://dl.bintray.com/rabbitmq/debian buster main" | tee /etc/apt/sources.list.d/bintray.rabbitmq.list
# echo "deb https://dl.bintray.com/rabbitmq-erlang/debian buster erlang-22.x" | sudo tee -a /etc/apt/sources.list.d/bintray.erlang.list 
# apt-get update
# apt-get install rabbitmq-server
```

RabbitMQ is by default attached to `systemd` and is running after installation.
To check is rabbitmq-server running. Look for status, should be `active`. 

```text
# systemctl status rabbitmq-server
● rabbitmq-server.service - RabbitMQ broker
   Loaded: loaded (/lib/systemd/system/rabbitmq-server.service; enabled; vendor preset:
   Active: active (running) since Fri 2020-01-10 16:32:54 CET; 12min ago
 Main PID: 4771 (beam.smp)
   Status: "Initialized"
    Tasks: 84 (limit: 4689)
   Memory: 94.9M
   CGroup: /system.slice/rabbitmq-server.service
           ├─4771 /usr/lib/erlang/erts-10.6.1/bin/beam.smp -W w -A 64 -MBas ageffcbf -M
           ├─5019 erl_child_setup 32768
           ├─5042 inet_gethost 4
           └─5043 inet_gethost 4
```

Enable necessary plugins that we need later like ssl, management panel.

```text
# /usr/sbin/rabbitmq-plugins enable \
    rabbitmq_management \
    rabbitmq_management_agent \
    rabbitmq_auth_mechanism_ssl \
    rabbitmq_federation \
    rabbitmq_federation_management \
    rabbitmq_shovel \
    rabbitmq_shovel_management

The following plugins have been configured:
  rabbitmq_auth_mechanism_ssl
  rabbitmq_federation
  ...

Applying plugin configuration to rabbit@pw-ups02...
The following plugins have been enabled:
  rabbitmq_auth_mechanism_ssl
  rabbitmq_federation
  ...

started 8 plugins.
```

To ensure is everything is OK, login in a web browser to the RabbitMQ web management interface:

```text
http://localhost:15672

default user: guest
default password: guest
```

## MariaDB Installation

The *n6* database stores data of events, client organizations etc. In fact,
under the hood, there are two separate MariaDB databases: the *events
database* and the *auth database*.

```text
# apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xF1656F24C74CD1D8
# add-apt-repository 'deb http://sfo1.mirrors.digitalocean.com/mariadb/repo/10.3/debian buster main'
# apt-get update
# apt-get install dirmngr \
    libjemalloc-dev \
    libjemalloc2 \
    mariadb-server-10.3 \
    mariadb-plugin-tokudb \
    software-properties-common
```

Check whether `mariadb` is attached with `systemd`. To check `mariadb` is
running. Look for status, should be `active`. 

```text
# systemctl status mariadb
● mariadb.service - MariaDB 10.3.21 database server
   Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
  Drop-In: /etc/systemd/system/mariadb.service.d
           └─migrated-from-my.cnf-settings.conf, tokudb.conf
   Active: active (running) since Wed 2020-01-15 14:24:36 CET; 14s ago
     Docs: man:mysqld(8)
           https://mariadb.com/kb/en/library/systemd/
  Process: 6640 ExecStartPre=/usr/bin/install -m 755 -o mysql -g root -d /var/run/mysqld (code=exited, status=0/SUCCESS)
  Process: 6641 ExecStartPre=/bin/sh -c systemctl unset-environment _WSREP_START_POSITION (code=exited, status=0/SUCCESS)
  Process: 6643 ExecStartPre=/bin/sh -c [ ! -e /usr/bin/galera_recovery ] && VAR= ||   VAR=`/usr/bin/galera_recovery`; [ $? -eq 0 ]   && systemctl set-environment _WSREP_START_POSITION=$VAR || exit 1 (code=exite
  Process: 6689 ExecStartPost=/bin/sh -c systemctl unset-environment _WSREP_START_POSITION (code=exited, status=0/SUCCESS)
  Process: 6691 ExecStartPost=/etc/mysql/debian-start (code=exited, status=0/SUCCESS)
 Main PID: 6655 (mysqld)
   Status: "Taking your SQL requests now..."
    Tasks: 32 (limit: 4689)
   Memory: 92.2M
   CGroup: /system.slice/mariadb.service
           └─6655 /usr/sbin/mysqld
```


### Init database directory

In this step we create database and system tables. Stop running database

```text
# systemctl stop mariadb
# systemctl stop mysqld
```

Flag `-u` indicates user that `mysql` will run as. 

```text
# /usr/bin/mysql_install_db -u mysql
Installing MariaDB/MySQL system tables in '/var/lib/mysql' ...
OK

...
You can find additional information about the MySQL part at:
http://dev.mysql.com
Consider joining MariaDB's strong and vibrant community:
https://mariadb.org/get-involved/
```


#### [ERROR] TokuDB is not initialized because jemalloc is not loaded

There is few solutions. Check for [Check for Transparent HugePage Support on Linux](https://mariadb.com/kb/en/library/installing-tokudb/#check-for-transparent-hugepage-support-on-linux) and this section [about libjemalloc](https://mariadb.com/kb/en/library/installing-tokudb/#libjemalloc).

Ensure that you installed `libjemalloc`

```text
# apt-get install -y libjemalloc2
```

Find `libjemalloc2` and update in config.

```text
# ls -l /usr/lib/x86_64-linux-gnu/ | grep libjemalloc
-rw-r--r--  1 root root   646352 Feb 23  2019 libjemalloc.so.2
```

edit `/etc/mysql/mariadb.conf.d/tokudb.cnf` as follows

```ini
[mysqld_safe]
malloc-lib= /usr/lib/x86_64-linux-gnu/libjemalloc.so.2
```

Check for _Transparent HugePage Support_. Should be disabled - option [never]

```text
# cat /sys/kernel/mm/transparent_hugepage/enabled
always madvise [never]
```

You can disable them with:

```text
# echo never > /sys/kernel/mm/transparent_hugepage/enabled
# echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

Check again init mysql directory:

```text
# LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2 /usr/bin/mysql_install_db -u mysql
```

Start again database:

```text
# systemctl start mysqld
# systemctl start mariadb
```

Check you have access to database:

```text
# mysql -u root -p<your_password>
```

Check plugin `tokudb` is active from mysql shell:

```text
> show plugins;
...
TokuDB
TokuDB_user_data
TokuDB_user_data_exact
TokuDB_file_map
TokuDB_fractal_tree_info
TokuDB_fractal_tree_block_map
```



## MongoDB Instalation

N6 use MongoDB as archive. Every single collected event is stored in MongoDB
and can be restored in case of errors.

I referenced from this article [Install MongoDB Community Edition on Debian](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/) solution:

To install MongoDB do the following (as root):

```text
# wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
# echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/4.2 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
# apt-get update
# apt-get install -y mongodb-org
```

Check mongo version. *N6* supports version `4.2.*`

```text
# mongod --version
db version v4.2.2
git version: a0bbbff6ada159e19298d37946ac8dc4b497eadf
OpenSSL version: OpenSSL 1.1.1d  10 Sep 2019
allocator: tcmalloc
modules: none
build environment:
    distmod: debian10
    distarch: x86_64
    target_arch: x86_64
```

Create default storage for mongo:

```text
# mkdir -p /data/db
```

try to run mongo

```text
# mongod
```

Successfull output should looks similar to output below:

```text
# mongod
2019-09-05T14:20:54.360+0200 I STORAGE  [main] Max cache overflow file size custom option: 0
2019-09-05T14:20:54.362+0200 I CONTROL  [main] Automatically disabling TLS 1.0, to force-enable TLS 1.0 specify --sslDisabledProtocols 'none'
2019-09-05T14:20:54.367+0200 I CONTROL  [initandlisten] MongoDB starting : pid=9303 port=27017 dbpath=/data/db 64-bit host=pw-ups02
2019-09-05T14:20:54.367+0200 I CONTROL  [initandlisten] db version v4.0.12
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten] git version: 5776e3cbf9e7afe86e6b29e22520ffb6766e95d4
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.1.1c  28 May 2019
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten] allocator: tcmalloc
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten] modules: none
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten] build environment:
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten]     distmod: debian92
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten]     distarch: x86_64
2019-09-05T14:20:54.368+0200 I CONTROL  [initandlisten]     target_arch: x86_64
...
2019-09-05T14:20:55.039+0200 I STORAGE  [initandlisten] createCollection: local.startup_log with generated UUID: 7f6a72d1-57a7-4b12-842d-cd2e91959df6
2019-09-05T14:20:55.069+0200 I FTDC     [initandlisten] Initializing full-time diagnostic data capture with directory '/data/db/diagnostic.data'
2019-09-05T14:20:55.085+0200 I NETWORK  [initandlisten] waiting for connections on port 27017
2019-09-05T14:20:55.088+0200 I STORAGE  [LogicalSessionCacheRefresh] createCollection: config.system.sessions with generated UUID: ebd42929-32e9-41e2-a818-8b0c6b8d7393
2019-09-05T14:20:55.132+0200 I INDEX    [LogicalSessionCacheRefresh] build index on: config.system.sessions properties: { v: 2, key: { lastUse: 1 }, name: "lsidTTLIndex", ns: "config.system.sessions", expireAfterSeconds: 1800 }
2019-09-05T14:20:55.132+0200 I INDEX    [LogicalSessionCacheRefresh] 	 building index using bulk method; build may temporarily use up to 500 megabytes of RAM
2019-09-05T14:20:55.136+0200 I INDEX    [LogicalSessionCacheRefresh] build index done.  scanned 0 total records. 0 secs
```

Terminate (Ctrl + C) and start MongoDB with `systemd`:

```text
# systemctl start mongod
# systemctl status mongod
● mongod.service - MongoDB Database Server
   Loaded: loaded (/lib/systemd/system/mongod.service; disabled; vendor preset: enabled
   Active: active (running) since Tue 2020-01-14 18:12:21 CET; 1min 22s ago
     Docs: https://docs.mongodb.org/manual
 Main PID: 21281 (mongod)
   Memory: 81.6M
   CGroup: /system.slice/mongod.service
           └─21281 /usr/bin/mongod --config /etc/mongod.conf

Jan 14 18:12:21 debian systemd[1]: Started MongoDB Database Server.
``` 

Check if you are able to connect to mongo console:

```text
# mongo
MongoDB shell version v4.0.14
connecting to: mongodb://127.0.0.1:27017/?gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("eeb1d020-955c-4b74-9c00-729c0da188f9") }
MongoDB server version: 4.2.2
WARNING: shell and server versions do not match
Server has startup warnings: 
....
>
```


## Apache Installation

_N6_ uses apache as reverse proxy for services like `N6RestAPI` or `N6AdminPanel`
and as http server for `N6Portal`.

```text
# apt-get install apache2 libapache2-mod-wsgi
```

Check if `apache2` is started with `systemd`: 

```text
# systemctl status apache2
● apache2.service - The Apache HTTP Server
   Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2020-01-14 18:07:49 CET; 27min ago
     Docs: https://httpd.apache.org/docs/2.4/
 Main PID: 20852 (apache2)
    Tasks: 55 (limit: 4689)
   Memory: 13.7M
   CGroup: /system.slice/apache2.service
           ├─20852 /usr/sbin/apache2 -k start
           ├─20854 /usr/sbin/apache2 -k start
           └─20855 /usr/sbin/apache2 -k start

Jan 14 18:07:49 debian systemd[1]: Starting The Apache HTTP Server...
Jan 14 18:07:49 debian apachectl[20848]: AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Jan 14 18:07:49 debian systemd[1]: Started The Apache HTTP Server.
```

While `apache2` running, enable required to run `n6` modules:

Enable modules:

```text
# /usr/sbin/a2enmod ssl
...
Enabling module socache_shmcb.
Enabling module ssl.
```

```text
# /usr/sbin/a2enmod rewrite
...
Enabling module rewrite.
```

To run modules you need to restart `apache2`

```text
# systemctl restart apache2
```

## N6 Installation

### Debian packages installation

```text
# apt-get update
# apt-get install \
    build-essential \
    curl \
    default-libmysqlclient-dev \
    iputils-ping \
    ldap-utils \
    libapache2-mod-wsgi \
    libattr1-dev \
    libcurl4-openssl-dev \
    libffi-dev \
    libfuse-dev \
    libgeoip1 \
    libldap2-dev \
    libsasl2-dev \
    libssl-dev \
    libxml2-dev \
    libxslt1-dev \
    libyajl2 \
    nodejs \
    npm \
    pkg-config \
    python \
    python2.7-dev \
    python-ldap \
    python-mysqldb \
    python-pastedeploy \
    python-pip \
    python-pycurl \
    python-setuptools \
    python-virtualenv \
    rsyslog \
    ssh \
    sudo \
    supervisor \
    swig \
    wget
# apt-get clean
```

> Note: Add the "contrib" repository in `/etc/apt/sources.list` if needed.

### Create user _Dataman_

_n6_ is forcing you to use his user called `dataman`. First create group for him:

```text
# /usr/sbin/groupadd dataman
```

We should keep `n6` repository in _dataman_ home. User should have access to `apache` files.

```text
# /usr/sbin/useradd -rm \
    -d /home/dataman \
    -s /bin/bash \
    -p '' \
    -g dataman \
    -G www-data \
    dataman
```

### Installation N6 modules

With commands below change shell user to _dataman_

```text
# apt-get install git
# su - dataman
```

Logged as user _dataman_ clone the *n6* git repository to `/home/dataman/n6`:

```bash
$ git clone https://github.com/CERT-Polska/n6.git n6
```

#### *Virtualenv* initialization

Create and activate a Python *virtualenv* called `env`:

```bash
$ virtualenv env
$ source env/bin/activate
(env)$
```

#### Installation *n6* modules

For typical installation type in cloned `n6` directory:

```bash
(env)$ cd n6
(env)$ python do_setup.py N6Lib N6Core N6SDK N6RestApi N6Portal N6AdminPanel
```

##### [ERROR] Python package installation `mysql-python` failed

There might be an issue with python package `mysql-python` while installing `N6Lib`.

See more at [defectDojo issue 407](https://github.com/DefectDojo/django-DefectDojo/issues/407)

Quick command to resolve (as root):

`# sed '/st_mysql_options options;/a unsigned int reconnect;' /usr/include/mysql/mysql.h -i.bkp`

After suucessful installation try autocomplete in bash n6 components.

```bash
(env)$ n6  # <- try the TAB key directly after typing "n6" to see autocompletion
```


### Configuration

To create configuration files required for `N6Core` components to work, run the command:

```bash
(env)$ n6config
Copy sample configuration files to the system? [Y/n]
Y
No write access to '/etc/n6'. Write to '/home/dataman/.n6' instead? [Y/n]
Y
Success.
```

The configuration files should be created in `/home/dataman/.n6`.

```text
(env)$ ls /home/dataman/.n6/
00_global.conf  05_enrich.conf  07_comparator.conf  09_manage.conf
23_filter.conf  70_badips.conf  70_greensnow.conf  70_packetmail.conf
70_zone_h.conf  02_archiveraw.conf  07_aggregator.conf  09_auth_db.conf
21_recorder.conf  70_abuse_ch.conf  70_dns_bh.conf  70_misp.conf  70_spam404.conf
logging.conf
```

#### Logging

Let's adjust logging configuration in `/home/dataman/.n6/logging.conf`

The simplest configuration would be:

```ini
[loggers]
keys = root

[handlers]
keys = syslog, stream

[formatters]
keys = n6_syslog_handler, standard

[logger_root]
level = INFO
handlers = syslog, stream

[handler_stream]
class = StreamHandler
level = INFO
formatter = standard
args = (sys.stdout,)

[handler_syslog]
class = n6lib.log_helpers.N6SysLogHandler
level = WARNING
formatter = n6_syslog_handler
args = ('/dev/log',)

[formatter_standard]
format = n6: %(levelname) -10s %(asctime)s %(name) -25s in %(funcName)s() (#%(lineno)d): %(message)s

[formatter_n6_syslog_handler]
format = n6: %(levelname) -10s %(asctime)s %(script_basename)s, %(name)s in %(funcName)s() (#%(lineno)d): %(message)s
class = n6lib.log_helpers.NoTracebackCutFormatter
```


#### Enricher

Edit `.n6/05_enrich.conf` to set proper recursive resolver. Remove comments if needed.

```ini
[enrich]
dnshost=8.8.8.8
dnsport=53
geoippath= ; /home/dataman/yourgeoip.db
asndatabasefilename= ; /home/dataman/yourgeoip.db
citydatabasefilename= ; /home/dataman/yourgeoip.db
excluded_ips= ; 0.0.0.0, 127.0.0.1
```

#### N6 Configuration for RabbitMQ

Configuration *n6* for `rabbitmq` you can find in following files:
- `/home/dataman/.n6/00_global.conf` 

In file `00_global.conf` change `port=5671` to `port=5672`. 

Let's try run one `n6` parser!

```bash
(env)$ n6parser_spam404
n6: INFO       2020-01-16 12:31:17,313 UTC n6lib.log_helpers         in configure_logging() (#133): logging configuration loaded from '/home/dataman/.n6/logging.conf'
n6: INFO       2020-01-16 12:31:17,316 UTC n6lib.config              in _load_n6_config_files() (#1042): Config files read properly: "/home/dataman/.n6/00_global.conf", "/home/dataman/.n6/02_archiveraw.conf", "/home/dataman/.n6/05_enrich.conf", "/home/dataman/.n6/07_aggregator.conf", "/home/dataman/.n6/07_comparator.conf", "/home/dataman/.n6/09_auth_db.conf", "/home/dataman/.n6/09_manage.conf", "/home/dataman/.n6/21_recorder.conf", "/home/dataman/.n6/23_filter.conf", "/home/dataman/.n6/70_abuse_ch.conf", "/home/dataman/.n6/70_badips.conf", "/home/dataman/.n6/70_dns_bh.conf", "/home/dataman/.n6/70_greensnow.conf", "/home/dataman/.n6/70_misp.conf", "/home/dataman/.n6/70_packetmail.conf", "/home/dataman/.n6/70_spam404.conf", "/home/dataman/.n6/70_zone_h.conf"
n6: INFO       2020-01-16 12:31:17,319 UTC n6.base.queue             in connect() (#459): Connecting to localhost
n6: INFO       2020-01-16 12:31:17,320 UTC pika.adapters.base_connection in _create_and_connect_to_socket() (#212): Connecting to ::1:5672
n6: INFO       2020-01-16 12:31:17,324 UTC n6.base.queue             in on_connection_open() (#492): Connection opened
n6: INFO       2020-01-16 12:31:17,343 UTC n6.base.queue             in open_channels() (#537): Creating new channels
```

Notice a last lines of this log. _N6Parser_ created channels, so it means _n6_ component
is connected with _rabbitmq_ server. Login to `rabbitmq-server` with browser
to `http://localhost:15672` and check tab `queues`. There should be new entry:

```text
spam404-com.scam-list
```

You can close parser with `ctrl+c`. Parser will gracefully close connection and exit.


### N6 Configuration for MysqlDB

Mysql setup config you can find at `/etc/mysql/my.cnf`. N6 provides his config
file located at `n6/etc/sql/mariadb.cnf`. Override (as root) this file and
restart database:

```text
# cp /home/dataman/n6/etc/mysql/conf.d/mariadb.cnf /etc/mysql/my.cnf
# systemctl restart mariadb
```

First of remove plugins from user

```text
# mysql -p -u root -e 'update mysql.user set plugin=" " where User="root";flush privileges;'
```

**Adjust *n6* configuration files:**

Edit as user `dataman` file `/home/dataman/.n6/21_recorder.conf`

```ini
[recorder]
uri = mysql://root:yourMysqlPassword@localhost/n6?unix_socket=/var/run/mysqld/mysqld.sock&charset=utf8&use_unicode = 1
echo = 0
wait_timeout = 28800
```

and do the same in `/home/dataman/.n6/09_auth_db.conf`:

```ini
[auth_db]
url = mysql://root:yourMysqlPassword@localhost/auth_db
```

(Note: here it is `url`, not `uri` as above.)

SQL files placed under `n6/etc/mysql/initdb` will create tables `events` and `client_to_event`
in database `n6`.

```bash
(env)$ mysql -p -u root < /home/dataman/n6/etc/mysql/initdb/1_create_tables.sql
```

Before run `n6/etc/mysql/initdb/2_create_indexes.sql` edit this file and change
following line:

> CREATE INDEX idx_event_url ON n6.event (url(**2048**));

to

> CREATE INDEX idx_event_url ON n6.event (url(**1024**));

It's known bug and will be fixed in next release!

```bash
(env)$ mysql -p -u root < /home/dataman/n6/etc/mysql/initdb/2_create_indexes.sql
```

Tables for authentication will be created using _n6_ script `n6create_and_initialize_auth_db`.

```bash
(env)$ n6create_and_initialize_auth_db -D
* Dropping auth database if it exists...
* Creating new auth database...
* Creating new auth database tables...
* Inserting `criteria_category` records...
  * CriteriaCategory "amplifier"
  * CriteriaCategory "bots"
  * CriteriaCategory "backdoor"
  * CriteriaCategory "cnc"
  * CriteriaCategory "deface"
  * CriteriaCategory "dns-query"
  * CriteriaCategory "dos-attacker"
  * CriteriaCategory "dos-victim"
  * CriteriaCategory "flow"
  * CriteriaCategory "flow-anomaly"
  * CriteriaCategory "fraud"
  * CriteriaCategory "leak"
  * CriteriaCategory "malurl"
  * CriteriaCategory "malware-action"
  * CriteriaCategory "other"
  * CriteriaCategory "phish"
  * CriteriaCategory "proxy"
  * CriteriaCategory "sandbox-url"
  * CriteriaCategory "scam"
  * CriteriaCategory "scanning"
  * CriteriaCategory "server-exploit"
  * CriteriaCategory "spam"
  * CriteriaCategory "spam-url"
  * CriteriaCategory "tor"
  * CriteriaCategory "vulnerable"
  * CriteriaCategory "webinject"
* Done.
```

**Warning: Flag `-D` removes auth tables!**

Add the "super-user" organization (with one user) and some other basic data to the auth database:

```bash
(env)$ n6populate_auth_db -F -i -t -s example.com login@example.com
Please, type in the password for the new user who will beidentified by organization id "example.com" and user login "login@example.com":
* Creating records...
Source "abuse-ch.spyeye-doms"
Source "abuse-ch.spyeye-ips"
Source "abuse-ch.zeus-doms"

...
Subsource "general access to packetmail-net.others-list"
Subsource "general access to spam404-com.scam-list"
Subsource "general access to zoneh.rss"
Org "example.com"
User "login@example.com"
* Done.
```

**IMPORTANT:**

Whenever you ran this line:

```bash
$ mysql -p -u root < /home/dataman/n6/etc/mysql/initdb/1_create_tables.sql
```

to reset database state, you need to examine following commands again:

```bash
(env)$ n6initialize_auth_db
(env)$ n6populate_auth_db -F -i -t -s example.com login@example.com
```

**IMPORTANT:**

* ORG_ID (here: `example.com`) must match the `O=` field in the user's client
certificate used for certificate-based  authentication to *n6* REST API and *n6* Portal.
* USER_LOGIN (here: `login@example.com`) must match the `CN=` field in the
user's client certificate used for certificate-based authentication to *n6* REST API and *n6* Portal.


### Create User Certificates

It is recommended to encrypt communication between *n6* and other tools and to
provide passwordless authentication. We need to create x509 certificates. Here 
we use the provided bash script, `generate_certs.sh`, to generate
the CA and one *server+client* certificate:

```text
(env)$ mkdir ~/certs
(env)$ cp /home/dataman/n6/etc/ssl/generate_certs.sh certs/
(env)$ cp /home/dataman/n6/etc/ssl/openssl.cnf certs/
(env)$ cd /home/dataman/certs
```

Just before run, edit file `generate_certs.sh` and find and edit following lines:

```text
CN=login@example.com
ORG=example.com
```

**Important: Values `CN` and `ORG` must be same as added by `n6populate_auth_db` user and organization!**

```text
(env)$ sed -i 's/sha1/sha256/' openssl.cnf
(env)$ ./generate_certs.sh
+ DAYS=1365
+ CN=login@example.com
+ ORG=example.com
...
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'login@example.com'
organizationName      :ASN.1 12:'example.com'
Certificate is to be certified until May 18 10:35:10 2023 GMT (1365 days)

Write out database with 1 new entries
Data Base Updated
```

Script should generate some files. Most important are: 
* _cert.pem_
* _key.pem_
* _N6-CA/cacert.pem_

Generated files we will use to make some requests to `N6RestAPI`. To authenticate
to `N6Portal` we need to convert just generated certificate to _p12_ and import to browser.

```bash
$(env)$ openssl pkcs12 -export -out ImportMetoWebBrowser.p12 -in cert.pem -inkey key.pem
```

and using your favourite browser import file `ImportMetoWebBrowser.p12`.


### N6 Configuration for MongoDB

Before start, be sure that `mongod` is running:

```text
# systemctl status mongod
```

Using `mongo` create users and create database for *n6* data. 

```text
# mongo
```

Copy paste content of file `n6/etc/mongo/initdb/create_users.js` queries below:

```sql
use n6;
<paste content of file>
```

**Adjust mongodb file configuration** `/etc/mongod.conf`

```yaml
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: false

systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

net:
  port: 27017
  bindIp: 0.0.0.0

security:
  authorization: enabled
```

Restart mongodb server. To run `mongod` on system startup you need to create
symlink on `systemd`

```text
# systemctl enable mongod
Created symlink /etc/systemd/system/multi-user.target.wants/mongod.service → /lib/systemd/system/mongod.service.
# systemctl restart mongod
```

Can check status of `mongodb`:

```text
# systemctl status mongod
● mongod.service - MongoDB Database Server
   Loaded: loaded (/lib/systemd/system/mongod.service; enabled; vendor preset:
   Active: active (running) since Thu 2019-09-05 15:41:50 CEST; 1s ago
     Docs: https://docs.mongodb.org/manual
 Main PID: 12803 (mongod)
   Memory: 40.0M
   CGroup: /system.slice/mongod.service
           └─12803 /usr/bin/mongod --config /etc/mongod.conf
```

**Adjust the *n6* Archiver configuration** `/home/dataman/.n6/02_archiveraw.conf`

```ini
[archiveraw]
mongohost = 127.0.0.1
mongoport = 27017
mongodb = n6
time_sleep_between_try_connect=5               ; time sleep(sek) between trying to reconnect.
count_try_connection=1000
uri = mongodb://admin:password@%(mongohost)s:%(mongoport)s/?authSource=n6&authMechanism=SCRAM-SHA-1
```

Let's test it! For this step we need configured _rabbitmq-server_ and _mongodb_.
In terminal run (as dataman) some n6 collector:

```bash
(env)$ n6collector_abusechsslblacklist
```

Collector should collect data, send gathered data to _rabbitmq_ and exit. Note
that in _rabbitmq_ management panel in queue `dba` there should at least one message.
Component `n6archiveraw` consume's messages from queue `dba` and archive them in
database `mongodb`.

```bash
(env)$ n6archiveraw
```

Process `n6archiveraw` stops on `ctrl+c` or `SIGTERM` signal. Wait a few seconds.
All messages from queue `dba` should be consumed by `n6archiveraw`.

There should be logs similar to below:

```bash
n6: INFO 2020-01-16 16:53:21,973 UTC pika.adapters.base_connection in _create_and_connect_to_socket() (#212): Connecting to ::1:5672
n6: INFO 2020-01-16 16:53:21,976 UTC n6.base.queue             in on_connection_open() (#492): Connection opened
n6: INFO 2020-01-16 16:53:21,976 UTC n6.base.queue             in open_channels() (#537): Creating new channels
n6: INFO 2020-01-16 16:53:22,436 UTC n6.archiver.archive_raw   in create_indexes() (#366): Create indexes: 'rid' on collection: u'abuse-ch.ssl-blacklist.201902.files'
n6: INFO 2020-01-16 16:53:22,534 UTC n6.archiver.archive_raw   in create_indexes() (#366): Create indexes: 'md5' on collection: u'abuse-ch.ssl-blacklist.201902.files'
```

Check mongo database

```bash
# mongo -u admin -p password --authenticationDatabase n6
> use n6;
> db.getCollectionNames()
[
    "abuse-ch.ssl-blacklist.201902.chunks",
    "abuse-ch.ssl-blacklist.201902.files",
]
> db.getCollection('abuse-ch.ssl-blacklist.201902.files').find()
{ "_id" : ObjectId("5e2095026e95522c7f86929c"), "received" : ISODate("2020-01-16T16:47:08Z"), "contentType" : "text/csv", "chunkSize" : 261120, "length" : 219846, "uploadDate" : ISODate("2020-01-16T16:53:22.655Z"), "http_last_modified" : "2020-01-11 14:00:00", "rid" : "8173d72f6d69142ceaa9cfa9ae908506", "md5" : "3a22aff3d9a3099f509d4cec45fe72ea" }
```

If you see similar output like above, then `n6archiveraw`, `mongodb`, `rabbitmq-server`
works as expected!


### N6 Configuration for Apache

Adjust some details:

```text
# /usr/sbin/usermod -a -G dataman www-data
# mkdir /home/dataman/env/.python-eggs
# chown dataman:www-data /home/dataman/env/.python-eggs
# cp /home/dataman/n6/etc/apache2/n6-api.conf /etc/apache2/sites-available/
# chown -R www-data:www-data /etc/apache2/sites-available/n6-api.conf
# chmod 775 /home/dataman/env/.python-eggs
# chmod 777 /home/dataman/n6/N6RestApi/production.ini
```


### *n6* Admin Panel

**Note**: to run this step you need created database *auth_db* - 
from section [N6 Configuration for MysqlDB](#n6-configuration-for-mysqldb) and created
certs from section [Create User Certificates](#create-user-certificates)

Create the *n6* Admin Panel configuration files, making them accessible for the `www-data` user:

```text
(env)$ cp n6/N6AdminPanel/n6adminpanel/admin_panel.conf .n6
(env)$ chmod -R 
```

Then, run the following command:

```text
(env)$ python -c 'import os, base64; print(base64.b64encode(os.urandom(16), b"-_").decode())'
```

...and set the resultant random string as the value of the `app_secret_key` option in the `[admin_panel]` section of the `/etc/n6/admin_panel.conf` configuration file:

```ini
[admin_panel]
app_secret_key = HerePasteTheGeneratedRandomString
```

Copy (as root) the Apache2 config from `n6/etc/apache2/n6-adminpanel.conf` to `/etc/apache2/sites-available/n6-adminpanel.conf`.

```text
# cp /home/dataman/n6/etc/apache2/n6-adminpanel.conf /etc/apache2/sites-available/n6-adminpanel.conf
```

Copy (as root) also `logging.info` to `/etc/n6`:

```text
# mkdir -p /etc/n6
# cp -R /home/dataman/.n6/ /etc/n6/
```

Edit file `/etc/apache2/sites-available/n6-adminpanel.conf` and adjust `env` path:

```text
    # change 'n6-env' to 'env' in both lines
    python-path=/home/dataman/n6-env/lib/python2.7/site-packages \
    python-eggs=/home/dataman/n6-env/.python-eggs
```

Then enable the site (as root):

```bash
# a2ensite n6-adminpanel
# systemctl reload apache2
```

The *n6* Admin Panel should be accessible via `https://server_IP_or_FQDN:4444/` (where `server_IP_or_FQDN`
is the address of your Apache server).

**WARNING:** In this Admin Panel configuration there is no authentication! (So, especially, do not
make this site public!)


### *n6* REST API

**Note**: to run this step you need created database *auth_db* - 
from section [N6 Configuration for MysqlDB](#n6-configuration-for-mysqldb) and created
certs from section [Create User Certificates](#create-user-certificates)

As user _dataman_ place the following content in file `n6/N6RestApi/n6-api.wsgi`:

```text
from pyramid.paster import get_app, setup_logging
ini_path = '/home/dataman/n6/N6RestApi/production.ini'
setup_logging(ini_path)
application = get_app(ini_path, 'main')
```

Set up connections to the databases in `n6/N6RestApi/production.ini`:

```ini
sqlalchemy.url = mysql://root:password@localhost/n6
auth_db.url = mysql://root:password@localhost/auth_db
```

Generate certs for your site as user _dataman_

Copy (as root) the Apache2 config from `/home/dataman/n6/N6RestApi/conf/n6-api.conf`
to `/etc/apache2/sites-available/n6-api.conf`.

Edit file `/etc/apache2/sites-available/n6-api.conf` and append line:

```text
<VirtualHost *:4443>
    ServerAdmin admin@localhost
    ServerName localhost  # add this line. Here should be your site name
...
    # change 'n6-env' to 'env' in both lines
    python-path=/home/dataman/env/lib/python2.7/site-packages \
    python-eggs=/home/dataman/env/.python-eggs
...
    # change certs path to generated certs from previous section
    SSLCertificateFile    /home/dataman/certs/cert.pem
    SSLCertificateKeyFile /home/dataman/certs/key.pem
    SSLCACertificateFile /home/dataman/certs/n6-CA/cacert.pem
```

Also set your _servername_ in `etc/apache2/apache2.conf`

```bash
# echo 'ServerName localhost' >> /etc/apache2/apache2.conf
```

Enable the site:

```bash
# a2ensite n6-api
# systemctl restart apache2
```

**Usage**

```bash
(env)$ cd ~/certs
(env)$ curl --cert cert.pem --key key.pem -k 'https://localhost:4443/search/events.json?time.min=2015-01-01T00:00:00'
[
]
```

This response means database with `events` is empty. 


### *n6* Portal

Install npm:

```text
# apt-get install -y nodejs npm
# npm i npm@latest -g
```

Edit the config file `n6/N6Portal/gui/src/config/config.json` and set the location of the *n6* Portal's backend API:

```json
{
    "baseURL": "https://localhost/api",
    "authCookieName": "auth_tkt",
    "APIURLs": {
      "eventSearch": "/search/events.json",
      "insideThreats": "/report/inside.json",
      "otherThreats": "/report/threats.json"
  }
}
```

Install dependencies and build GUI application:

```bash
(env)$ cd n6/N6Portal/gui
(env)$ npm install
(env)$ npm run build
```

In `n6/N6Portal/n6-portal.wsgi` place the following content:

```python
from pyramid.paster import get_app, setup_logging
ini_path = '/home/dataman/n6/N6Portal/production.ini'
setup_logging(ini_path)
application = get_app(ini_path, 'main')
```

Set up connections to the databases in `n6/N6Portal/production.ini`:

```ini
sqlalchemy.url = mysql://root:password@localhost/n6
auth_db.url = mysql://root:password@localhost/auth_db
```

Copy (as root) the Apache2 config from `n6/etc/apache2/n6-portal-api.conf`
to `/etc/apache2/sites-available/` and edit file.


Edit file `/etc/apache2/sites-available/n6-portal-api.conf` and append line:

```text
...
    # change 'n6-env' to 'env' in both lines
    python-path=/home/dataman/env/lib/python2.7/site-packages \
    python-eggs=/home/dataman/env/.python-eggs
...
    # ensure certs have valid paths
    SSLCertificateFile    /home/dataman/certs/cert.pem
    SSLCertificateKeyFile /home/dataman/certs/key.pem
    SSLCACertificateFile /home/dataman/certs/n6-CA/cacert.pem
```


```text
# cp /home/dataman/n6/etc/apache2/n6-portal-api.conf /etc/apache2/sites-available/
# a2ensite n6-portal-api
# systemctl restart apache2
```

The *n6* Portal should be accessible via `https://server_IP_or_FQDN/` (where `server_IP_or_FQDN` is the address of your Apache server).

**[ERROR]: Certificate not found. Add it in the browser to log in**

There is some solutions to this message:

1. N6Portal Api is not working

    Check is *n6-api-portal* available using curl. In case of wrong configuration
    portal should throw HTTP 500.

    ```bash
    (env)$ cd ~/certs
    (env)$ curl --cert cert.pem --key key.pem -k 'https://localhost/api/info'
    (env)$ {"certificate_fetched": true, "authenticated": false}
    ```

    If you get similar message to `500 Internal Server Error` then there is something
    wrong with:
    * `n6-portal-api.conf` configuration. Check all paths inside file are valid.
    * `n6/N6Portal/n6-portal.wsgi`: check if `ini_path` inside path is valid
    * `n6/N6Portal/production.ini` : check variables: `sqlalchemy.url` and 
       `auth_db.url`

2. Certificate is not imported
    
    To browse *n6-gui* browser needs certificate. Convert certificate from `~/certs`
    into `p12` file and import this to browser. Command below should on output
    give `ImportMetoWebBrowser.p12` file.
    
    ```bash
    (env)$ cd ~/certs
    (env)$ openssl pkcs12 -export -out ImportMetoWebBrowser.p12 -in cert.pem -inkey key.pem
    (env)$ chmod 777 ImportMetoWebBrowser.p12
    ```

3. Wrong credentials

    In this tutorial used certificates are generated to both: **authentication** and
    to provide SSL transport. 

    Check at *n6 admin-panel* (at `https://localhost:4444`) your user and organization
    exists. 
    
    ```text
    (env)$ cat ~/certs/generate_certs.sh
    ...
    CN=login@example.com
    ORG=example.com
    ...
    ```

    Value `ORG=example.com` means that at `https://localhost:4444/org/` exists row where 
    table header `Org Id` is `example.com`.

    Value `CN=login@example.com` means that at `https://localhost:4444/user/` exists row where
    login is equal to `login@example.com`. Go into this row and ensure that user is attached
    with org `Org "example.com"`.
    

3. Other issue

    Please scrap logs (as root) from file `/var/log/apache2/*-n6*.log` and make an issue on our
    github: https://github.com/CERT-Polska/n6


### Supervisor

Supervisor is a system for controlling process state under UNIX, useful to manage `N6Core` components.

```text
(env)$ pip install supervisor
```


Create dirs for configs and logs. Setup config in `~/supervisor/supervisord.conf`. 
Example config you can find in `n6/etc/supervisord/supervisord.conf`.

```text
(env)$ mkdir -p ~/supervisor/{log,programs}
(env)$ cp n6/etc/supervisord/supervisord.conf ~/supervisor
```

Generate programs and copy to supervisord directory:

```bash
(env)$ cd ~/n6/etc/supervisord/
(env)$ python get_parsers_conf.py
(env)$ cd programs
(env)$ sed -s -i 's/n6\-env/env/g' *.conf
(env)$ cp *.conf ~/supervisor/programs/
```

If you install *n6* in different virtualenv than recommended (i.e., other than `env`) 
then you have to make changes in all of the files in `n6/etc/supervisord/programs` with
proper virtualenv PATH:

```bash
command=/home/dataman/<ENV_NAME>/bin/{program_command}
environment=PATH="/home/dataman/<ENV_NAME>/bin/"
```

To run `supervisord`:

```text
(env)$ supervisord -c supervisor/supervisord.conf
```

To monitor `supervisord`:

```text
(env)$ supervisorctl -c supervisor/supervisord.conf

supervisor> status
n6aggregator                            RUNNING   pid 3922, uptime 0:00:15
n6archiveraw                            RUNNING   pid 3942, uptime 0:00:15
n6comparator                            RUNNING   pid 3957, uptime 0:00:15
n6enrich:n6enrich_00                    STARTING  
n6filter                                RUNNING   pid 3927, uptime 0:00:15
n6parser_abusechfeodotracker            RUNNING   pid 3929, uptime 0:00:15
n6parser_abusechfeodotracker201908      RUNNING   pid 3951, uptime 0:00:15
n6parser_abusechpalevodoms              RUNNING   pid 3938, uptime 0:00:15
n6parser_abusechpalevodoms201406        RUNNING   pid 3937, uptime 0:00:15
n6parser_abusechpalevoips               RUNNING   pid 3948, uptime 0:00:15
n6parser_abusechpalevoips201406         RUNNING   pid 3943, uptime 0:00:15
n6parser_abusechransomwaretracker       RUNNING   pid 3934, uptime 0:00:15
n6parser_abusechspyeyedoms              RUNNING   pid 3946, uptime 0:00:15
n6parser_abusechspyeyedoms201406        RUNNING   pid 3928, uptime 0:00:15
n6parser_abusechspyeyeips               RUNNING   pid 3921, uptime 0:00:15
n6parser_abusechspyeyeips201406         RUNNING   pid 3950, uptime 0:00:15
n6parser_abusechsslblacklist            RUNNING   pid 3935, uptime 0:00:15
n6parser_abusechsslblacklist201902      RUNNING   pid 3923, uptime 0:00:15
n6parser_abusechsslblacklistdyre        RUNNING   pid 3925, uptime 0:00:15
n6parser_abusechurlhausurls             RUNNING   pid 3932, uptime 0:00:15
n6parser_abusechzeusdoms                RUNNING   pid 3947, uptime 0:00:15
n6parser_abusechzeusdoms201406          RUNNING   pid 3936, uptime 0:00:15
n6parser_abusechzeusips                 RUNNING   pid 3955, uptime 0:00:15
n6parser_abusechzeusips201406           RUNNING   pid 3940, uptime 0:00:15
n6parser_abusechzeustracker             RUNNING   pid 3949, uptime 0:00:15
n6parser_badipsserverexploitlist        RUNNING   pid 3953, uptime 0:00:15
n6parser_dnsbhmalwaredomainscom         RUNNING   pid 3945, uptime 0:00:15
n6parser_dnsbhmalwaredomainscom201412   RUNNING   pid 3941, uptime 0:00:15
n6parser_dnsbhmalwaredomainscom201906   RUNNING   pid 3931, uptime 0:00:15
n6parser_greensnow                      RUNNING   pid 3944, uptime 0:00:15
n6parser_misp                           RUNNING   pid 3939, uptime 0:00:15
n6parser_packetmailothers               RUNNING   pid 3924, uptime 0:00:15
n6parser_packetmailratware              RUNNING   pid 3933, uptime 0:00:15
n6parser_packetmailscanning             RUNNING   pid 3926, uptime 0:00:15
n6parser_spam404                        RUNNING   pid 3954, uptime 0:00:15
n6parser_zonehrss                       RUNNING   pid 3952, uptime 0:00:15
n6recorder                              RUNNING   pid 3930, uptime 0:00:15
```

Check `rabbitmq` admin panel a look for a new queues. Also remember to run _n6collectors_ from crontab
or scripts.

### Working with the *n6* pipeline

![pipeline](pipeline.png)

* Run some collector to check data flow:

```bash
(env)$ n6collector_spam404
```

* Login to the RabbitMQ web management panel to check message queues.
* Login to the *n6* Portal and query the database.
* Query the *n6* REST API.
