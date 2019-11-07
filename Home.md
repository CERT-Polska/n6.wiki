# *n6*

*n6* (Network Security Incident eXchange) is a system to collect, manage and distribute security information on a large scale.

## Preparation of the operating system to work with *n6*

This installation guide assumes you use Linux Debian 10 (buster), with an ordinary non-root `dataman` user account created.

### Required Debian packages

```text
# apt-get update
# apt-get install -y \
        build-essential \
        curl \
        default-libmysqlclient-dev \
        git \
        iputils-ping \
        pkg-config \
        python2.7-dev \
        python-ldap \
        python-mysqldb \
        python-pastedeploy \
        python-pip \
        python-pycurl \
        python-virtualenv \
        python-setuptools \
        ldap-utils \
        libattr1-dev \
        libldap2-dev \
        libffi-dev \
        libfuse-dev \
        libsasl2-dev \
        libssl-dev \
        libyajl2 \
        libxml2-dev \
        libxslt1-dev \
        mc \
        mercurial \
        procps \
        slapd \
        sudo \
        swig \
        vim \
        wget
# apt-get clean
```

> Note: Add the "contrib" repository in `/etc/apt/sources.list` if needed.

_n6_ is forcing you to use his user called `dataman`. In order to create user

```text
# /usr/sbin/useradd --create-home --shell /bin/bash dataman
# su - dataman
```

## Installation

Clone the *n6* git repository to `/home/dataman/n6`:

```bash
$ git clone https://github.com/CERT-Polska/n6.git n6
```

## *Virtualenv* initialization

Create and activate a Python *virtualenv* called `n6-env`:

```bash
$ virtualenv n6-env
$ source n6-env/bin/activate
```

## Installation of *n6* components

For typical installation type in cloned `n6` directory:

```bash
(n6-env)$ cd n6
(n6-env)$ python do_setup.py N6Lib N6Core N6SDK N6RestApi N6Portal N6AdminPanel
```

### [ERROR] Python package installation `mysql-python` failed

There might be an issue with python package `mysql-python` while installing `N6Lib`.

See more at [defectDojo issue 407](https://github.com/DefectDojo/django-DefectDojo/issues/407)

Quick command to resolve:

`# sed '/st_mysql_options options;/a unsigned int reconnect;' /usr/include/mysql/mysql.h -i.bkp`

### [ERROR] error: zope.interface 4.6.0 is installed but zope.interface==4.5.0 is required by set(['n6lib'])

Module N6Lib dependencies are in conflict with other `n6` modules. Resolve it by upgrade version.

```
(n6-env)$ sed 's/zope.interface==4.5.0/zope.interface==4.6.0/1' N6Lib/requirements -i
(n6-env)$ sed 's/zope.deprecation==4.3.0/zope.deprecation==4.4.0/1' N6Lib/requirements -i
```

After suucessful installation try in bash run n6 components.

```bash
(n6-env)$ n6  # <- try the TAB key directly after typing "n6" to see autocompletion
```

## RabbitMQ

RabbitMQ is open source message broker software (sometimes called message-oriented middleware) that implements the Advanced Message Queuing Protocol (AMQP). RabbitMQ is responsible for communication between most of the components of *n6*.

```text
# apt-get install rabbitmq-server
```

### Generate certificates

It is recommended to encrypt communication between *n6* and RabbitMQ, and to provide passwordless authentication.
To do so we need to create x509 certificates. Use the provided bash script, `generate_certs.sh`, to generate the CA and one *server+client* certificate:

```bash
(n6-env)$ mkdir certs
(n6-env)$ cp /home/dataman/n6/etc/ssl/* certs/
(n6-env)$ cd certs
(n6-env)$ ./generate_certs.sh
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

### Create configuration file for RabbitMQ

Create configuration file for broker: `/etc/rabbitmq/rabbitmq.config`. Config example is in `n6/etc/rabbitmq/rabbitmq.config`.

```text
# cp /home/dataman/n6/etc/rabbitmq/rabbitmq.config /etc/rabbitmq/rabbitmq.config
```

### Enable necessary plugins and restart the service

> make sure rabbitmq-server is running, use command
> `# systemctl status rabbitmq-server`

```text
# rabbitmq-plugins enable rabbitmq_management rabbitmq_management_agent rabbitmq_auth_mechanism_ssl rabbitmq_federation rabbitmq_federation_management rabbitmq_shovel rabbitmq_shovel_management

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

### Change access permission details

```text
# usermod -aG dataman rabbitmq
# chmod 640 /home/dataman/certs/key.pem
# systemctl restart rabbitmq-server
```

**Check if the broker is working:** log-in in a web browser to the RabbitMQ web management interface:

```text
https://localhost:15671

default user: guest
default password: guest
```

**Add users and permissions for *n6* components**

```text
# rabbitmqctl add_user login@example.com n6component
# rabbitmqctl set_permissions -p / login@example.com ".*" ".*" ".*"
```

Note that `login@example.com` is the user provided in the `CN` field in the `generate_certs.sh` script.

[More information about RabbitMQ CLI management...](https://www.rabbitmq.com/management-cli.html)

## Basic `N6Core` configuration

To create configuration files required for `N6Core` components to work, run the command:

```bash
(n6-env)$ n6config
Copy sample configuration files to the system? [Y/n]
Y
No write access to '/etc/n6'. Write to '/home/dataman/.n6' instead? [Y/n]
Y
Success.
```

The configuration files should be created in `/home/dataman/.n6`.

```text
(n6-env)$ ls /home/dataman/.n6/
00_global.conf  05_enrich.conf  07_comparator.conf  09_manage.conf
23_filter.conf  70_badips.conf  70_greensnow.conf  70_packetmail.conf
70_zone_h.conf  02_archiveraw.conf  07_aggregator.conf  09_auth_db.conf
21_recorder.conf  70_abuse_ch.conf  70_dns_bh.conf  70_misp.conf  70_spam404.conf
logging.conf
```

### Communication with RabbitMQ

Edit the `/home/dataman/.n6/00_global.conf` file and change to following form:

```ini
[rabbitmq]
host=localhost
url=%(host)s
port=5671
ssl=1
path_to_cert=/home/dataman/certs
ssl_ca_certs=%(path_to_cert)s/n6-CA/cacert.pem
ssl_certfile=%(path_to_cert)s/cert.pem
ssl_keyfile=%(path_to_cert)s/key.pem
heartbeat_interval=30
heartbeat_interval_parsers=600
```

### Logging

Let's adjust logging configuration in `/home/dataman/.n6/logging.conf`, e.g.:

```ini
[loggers]
keys = root

[handlers]
keys = syslog

[formatters]
keys = n6_syslog_handler

[logger_root]
level = WARNING
handlers = syslog

[handler_syslog]
class = n6lib.log_helpers.N6SysLogHandler
level = WARNING
formatter = n6_syslog_handler
args = ('/dev/log',)

[formatter_n6_syslog_handler]
format = n6: %(levelname) -10s %(asctime)s %(script_basename)s, %(name)s in %(funcName)s() (#%(lineno)d): %(message)s
class = n6lib.log_helpers.NoTracebackCutFormatter
```

### Other configuration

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

## MariaDB

The *n6* database stores data of events, client organizations etc. (In fact, under the hood, there are two separate MariaDB databases: the *events database* and the *auth database*.)

### Installation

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

### Configuration

Setup config in `/etc/mysql/my.cnf`. Config sample is in `n6/etc/sql/mariadb.cnf` or just copy

```text
# cp /home/dataman/n6/etc/sql/mariadb.cnf /etc/mysql/my.cnf
# systemctl restart mariadb
```

*Schema*
Create databases and tables:

> Note: make sure rabbitmq-server is running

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

edit `/etc/mysql/my.cnf` as follows

```ini
[mysqld_safe]
malloc-lib= /usr/lib/x86_64-linux-gnu/libjemalloc.so.2
```

restart as root mysqld and mariadb

```text
# systemctl restart mysqld
# systemctl restart mariadb
```

### Creating database schema

```text
# mysql -p -u root < /home/dataman/n6/etc/sql/create_tables.sql
```

Optionally create indexes:

```text
# mysql -p -u root < /home/dataman/n6/etc/sql/create_indexes.sql
```

Remove plugins from user

```text
# mysql -p -u root -e 'update mysql.user set plugin=" " where User="root";flush privileges;'
```

**Adjust *n6* configuration files:**

edit as user `dataman` files `/home/dataman/.n6/21_recorder.conf`:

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

Run the following commands to create necessary auth database tables:

```ini
(n6-env)$ n6initialize_auth_db
* Creating new auth database tables...
* Done.
```

Add the "super-user" organization (with one user) and some other basic data to the auth database:

```ini
(n6-env)$ n6populate_auth_db -F -i -t -s example.com login@example.com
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

```text
mysql -p -u root < /home/dataman/n6/etc/sql/create_tables.sql
```

to reset database state, you need to examine following commands again:

```bash
(n6-env)$ n6initialize_auth_db
(n6-env)$ n6populate_auth_db -F -i -t -s example.com login@example.com
```

**IMPORTANT:**

* ORG_ID (here: `example.com`) must match the `O=` field in the user's client certificate used for certificate-based  authentication to *n6* REST API and *n6* Portal.
* USER_LOGIN (here: `login@example.com`) must match the `CN=` field in the the user's client certificate used for certificate-based authentication to *n6* REST API and *n6* Portal.

## MongoDB

To install MongoDB do the following:

```text
# wget -qO - https://www.mongodb.org/static/pgp/server-4.0.asc | apt-key add -
OK
# apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
# echo "deb http://repo.mongodb.org/apt/debian stretch/mongodb-org/4.0 main" | tee /etc/apt/sources.list.d/mongodb-org-4.0.list
# apt-get update && apt-get install -y mongodb-org
```

In case of error:

`mongodb-org : Depends: mongodb-org-server`

I referenced from this article [Install MongoDB 4 on Debian 10](https://linuxhint.com/install_mongodb_debian_10/) solution:

```text
# apt-get update && apt-get install -y mongodb-org
...
The following packages have unmet dependencies:
 mongodb-org : Depends: mongodb-org-server but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
```

and again:

```text
# apt-get install -y mongodb-org-server
...
The following packages have unmet dependencies:
 mongodb-org-server : Depends: libcurl3 (>= 7.16.2) but it is not installable
E: Unable to correct problems, you have held broken packages.

# echo "deb http://deb.debian.org/debian/ stretch main" | sudo tee /etc/apt/sources.list.d/debian-stretch.list
# apt-get update
# apt-get install -y libcurl3 mongodb-org
```

Check mongo version. N6 supports version `4.0.*`

```text
# mongod --version
db version v4.0.12
git version: 5776e3cbf9e7afe86e6b29e22520ffb6766e95d4
OpenSSL version: OpenSSL 1.1.1c  28 May 2019
allocator: tcmalloc
modules: none
build environment:
    distmod: debian92
    distarch: x86_64
    target_arch: x86_64
```

try to run mongo from root

```text
# mongod
```

in case of error `code:100` like this:

```text
2019-09-05T14:15:31.600+0200 I STORAGE  [main] Max cache overflow file size custom option: 0
2019-09-05T14:15:31.602+0200 I CONTROL  [main] Automatically disabling TLS 1.0, to force-enable TLS 1.0 specify --sslDisabledProtocols 'none'
...
2019-09-05T14:15:31.606+0200 I STORAGE  [initandlisten] exception in initAndListen: NonExistentPath: Data directory /data/db not found., terminating
...
2019-09-05T14:15:31.606+0200 I CONTROL  [initandlisten] shutting down with code:100
```

create directory for mongo storage:

```text
# mkdir -p /data/db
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

In second terminal, while `mongod` is running, using `mongo admin` create users and create database for *n6* data:

```text
# mongo admin
```

Copy paste `sql` queries below:

```sql
use n6;
db.createUser({
  user: "admin",
  pwd: "password",
  "roles": [
    {
      "role": "dbOwner",
      "db": "n6"
    },
  ]
});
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

Restart mongodb server. To run `mongod` on system startup you need to enable him on `systemctl`

```text
# systemctl enable mongod.service
Created symlink /etc/systemd/system/multi-user.target.wants/mongod.service → /lib/systemd/system/mongod.service.
# systemctl start mongod.service
```

You can check status of `mongodb` in a few ways:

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

### Archiver configuration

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

## Apache

```text
# apt-get install apache2 libapache2-mod-wsgi
```

Adjust some details:

```text
# usermod -a -G dataman www-data
# mkdir /home/dataman/n6-env/.python-eggs
# chown dataman:www-data /home/dataman/n6-env/.python-eggs
# chown -R www-data:www-data /etc/apache2/sites-available/n6-api.conf
# chmod 775 /home/dataman/n6-env/.python-eggs
# chmod 777 /home/dataman/n6/N6RestApi/production.ini
```

Enable modules:

```text
# a2enmod ssl
Considering dependency setenvif for ssl:
Module setenvif already enabled
Considering dependency mime for ssl:
Module mime already enabled
Considering dependency socache_shmcb for ssl:
Enabling module socache_shmcb.
Enabling module ssl.
See /usr/share/doc/apache2/README.Debian.gz on how to configure SSL and create self-signed certificates.
To activate the new configuration, you need to run:
  systemctl restart apache2

# a2enmod wsgi
Module wsgi already enabled
# apache2ctl configtest
Syntax OK
# systemctl restart apache2
```

## *n6* REST API

In `n6/N6RestApi/n6-api.wsgi` place the following content:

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

Generate certs for your site as user `dataman`

> Note: you can change your site name to other name. Line below will generate certs for site named `example.com`

```bash
mkdir -p ~/rest-api/{certs,conf}
cp ~/n6/etc/ssl/* ~/rest-api/certs
cp ~/n6/etc/apache2/n6-api.conf ~/rest-api/conf
cd ~/rest-api/certs
sed -i 's/CN=login@example.com/CN=example.com/' generate_certs.sh
./generate_certs.sh
cd ~/rest-api/conf
sed -i 's/certs/rest-api\/certs/' n6-api.conf
```

Edit file `/home/dataman/rest-api/conf/n6-api.conf` and append line:

```text
<VirtualHost *:4443>
    ServerAdmin admin@localhost
    ServerName example.com  # append this line. Here should be your site name
```

Copy the Apache2 config from `/home/dataman/rest-api/conf/n6-api.conf` to `/etc/apache2/sites-available/n6-api.conf`.

Enable the site:

```bash
a2ensite n6-api
systemctl restart apache2
```

**Usage**

```bash
curl --cert cert.pem --key key.pem -k 'https://localhost:4443/search/events.json?time.min=2015-01-01T00:00:00'
```

## *n6* Portal

Install npm:

```text
# apt-get install -y nodejs npm
# npm i npm@latest -g
```

Edit the config file `n6/N6Portal/gui/src/config/config.json` and set the location of the *n6* Portal's backend API:

```json
{
    "baseURL": "https://localhost:4443/api",
    "authCookieName": "auth_tkt",
    "APIURLs": {
      "eventSearch": "/search/events.json",
      "insideThreats": "/report/inside.json",
      "otherThreats": "/report/threats.json"
  }
}
```

Install dependencies:

```bash
(n6-env)$ cd n6/N6Portal/gui
(n6-env)$ npm install
```

Build the GUI application:

```bash
(n6-env)$ npm run build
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

Copy the Apache2 config from `n6/etc/apache2/n6-portal-api.conf` to `/etc/apache2/sites-available/n6-portal-api.conf`.

Enable the `rewrite` module and the site:

```text
# cp /home/dataman/n6/etc/apache2/n6-portal-api.conf /etc/apache2/sites-available/
# a2ensite n6-portal-api
# a2enmod rewrite
# systemctl restart apache2
```

The *n6* Portal should be accessible via `https://server_IP_or_FQDN/` (where `server_IP_or_FQDN` is the address of your Apache server).

## *n6* Admin Panel

Create the *n6* Admin Panel configuration files, making them accessible for the `www-data` user:

```text
# mkdir /etc/n6
# chown root:www-data /etc/n6
# chmod 750 /etc/n6
# cat /home/dataman/.n6/09_auth_db.conf > /etc/n6/09_auth_db.conf
# cat /home/dataman/.n6/logging.conf > /etc/n6/logging.conf
# cat /home/dataman/n6/N6AdminPanel/n6adminpanel/admin_panel.conf > /etc/n6/admin_panel.conf
```

Then, run the following command:

```bash
python -c 'import os, base64; print(base64.b64encode(os.urandom(16), b"-_").decode())'
```

...and set the resultant random string as the value of the `app_secret_key` option in the `[admin_panel]` section of the `/etc/n6/admin_panel.conf` configuration file:

```ini
[admin_panel]
app_secret_key = HerePasteTheGeneratedRandomString
```

Copy the Apache2 config from `n6/etc/apache2/n6-adminpanel.conf` to `/etc/apache2/sites-available/n6-adminpanel.conf`.

```text
# cp /home/dataman/n6/etc/apache2/n6-adminpanel.conf /etc/apache2/sites-available/n6-adminpanel.conf
```

Then enable the site:

```bash
a2ensite n6-adminpanel
systemctl reload apache2
```

The *n6* Admin Panel should be accessible via `https://server_IP_or_FQDN:4444/` (where `server_IP_or_FQDN` is the address of your Apache server).

**WARNING:** In this Admin Panel configuration there is no authentication! (So, especially, do not expose the site publicly!)

## Supervisor

Supervisor is a system for controlling process state under UNIX, useful to manage `N6Core` components.

```text
# apt-get install supervisor
```

Setup config in `/etc/supervisor/supervisord.conf`. Config example is in `n6/etc/supervisord/supervisord.conf`.

```text
# cp /home/dataman/n6/etc/supervisord/supervisord.conf /etc/supervisor/supervisord.conf
```

Create dirs for configs and logs:

```text
(n6-env)$ mkdir -p /home/dataman/supervisor/log /home/dataman/supervisor/programs
```

Restart supervisord:

```text
# systemctl restart supervisor
```

Generate supervisor configs:

```bash
(n6-env)$ cd ~/n6/etc/supervisord/
(n6-env)$ python get_parsers_conf.py
```

If you install *n6* in different virtualenv than recommended (i.e., other than `n6-env`) you have to make changes in all of the files in `n6/etc/supervisord/programs` with proper virtualenv PATH:

```bash
command=/home/dataman/<ENV_NAME>/bin/{program_command}
environment=PATH="/home/dataman/<ENV_NAME>/bin/"
```

Copy configs to supervisor config dir:

```bash
(n6-env)$ cp programs/*.conf ~/supervisor/programs/
```

Add reload configs:

```bash
(n6-env)$ supervisorctl
supervisor> update
n6aggregator: added process group
n6archiveraw: added process group
n6comparator: added process group
n6enrich: added process group
n6filter: added process group
n6parser_abusechfeodotracker: added process group
n6parser_abusechpalevodoms: added process group
n6parser_abusechpalevodoms201406: added process group
n6parser_abusechpalevoips: added process group
n6parser_abusechpalevoips201406: added process group
n6parser_abusechransomwaretracker: added process group
n6parser_abusechspyeyedoms: added process group
n6parser_abusechspyeyedoms201406: added process group
n6parser_abusechspyeyeips: added process group
n6parser_abusechspyeyeips201406: added process group
n6parser_abusechsslblacklist: added process group
n6parser_abusechsslblacklist201902: added process group
n6parser_abusechsslblacklistdyre: added process group
n6parser_abusechurlhausurls: added process group
n6parser_abusechzeusdoms: added process group
n6parser_abusechzeusdoms201406: added process group
n6parser_abusechzeusips: added process group
n6parser_abusechzeusips201406: added process group
n6parser_abusechzeustracker: added process group
n6parser_badipsserverexploitlist: added process group
n6parser_dnsbhmalwaredomainscom: added process group
n6parser_dnsbhmalwaredomainscom201412: added process group
n6parser_greensnow: added process group
n6parser_misp: added process group
n6parser_packetmailothers: added process group
n6parser_packetmailratware: added process group
n6parser_packetmailscanning: added process group
n6parser_spam404: added process group
n6parser_zonehrss: added process group
n6recorder: added process group
```

Default commands in `supervisorctl`:

```bash
supervisorctl> help
```

## Working with the *n6* pipeline

![pipeline](pipeline.png)

* Run some collector to check data flow:

```bash
(n6-env)$ n6collector_spam404
```

* Login to the RabbitMQ web management panel to check message queues.
* Login to the *n6* Portal and query the database.
* Query the *n6* REST API.
