# *n6*

*n6* (Network Security Incident eXchange) is a system to collect, manage and distribute security information on a large scale.

## Preparation of the operating system to work with *n6*

This installation guide assumes you use Linux Debian 9 (Stretch), with an ordinary non-root `dataman` user account created.

### Required Debian packages

```
# apt-get update
# apt-get install -y \
                    curl \
                    python-pip \
                    python-dev \
                    python-pycurl \
                    python-virtualenv \
                    python-pastedeploy \
                    libxml2-dev \
                    libxslt1-dev \
                    libldap2-dev \
                    libsasl2-dev \
                    libyajl2 \
                    swig \
                    pkg-config \
                    default-libmysqlclient-dev \
                    libssl-dev \
                    libffi-dev \
                    libattr1-dev \
                    libfuse-dev \
                    procps \
                    libgeoip1 \
                    ldap-utils \
                    wget \
                    geoip-database-contrib \
                    git
```
(Add the "contrib" repository in `/etc/apt/sources.list` if needed.)



## *n6* source code

Clone the *n6* git repository to `/home/dataman/n6`:
```
$ cd /home/dataman
$ git clone https://github.com/CERT-Polska/n6.git n6   # or: git clone git@github.com:CERT-Polska/n6.git n6
```

## *Virtualenv* initialization

Create a Python *virtualenv* called `n6-env`:
```
$ virtualenv n6-env
```

Then, activate it:
```
$ source n6-env/bin/activate
```

## Installation of *n6* components

For typical installation (`N6Core`, `N6RestApi`, `N6Portal`, `N6AdminPanel`):
```
(n6-env)$ cd n6
(n6-env)$ ./do_setup.py -u N6Core N6RestApi N6Portal N6AdminPanel
```

Note that component executables are installed in default PATH:
```
(n6-env)$ n6  # <- try the TAB key directly after typing "n6"
```

## RabbitMQ

RabbitMQ is open source message broker software (sometimes called message-oriented middleware) that implements the Advanced Message Queuing Protocol (AMQP). RabbitMQ is responsible for communication between most of the components of *n6*.

### Installation

```
# apt-get install rabbitmq-server
```

**Generate certificates**

It is recommended to encrypt communication between *n6* and RabbitMQ, and to provide passwordless authentication.
To do so we need to create x509 certificates. Use the provided bash script, `generate_certs.sh`, to generate the CA and one *server+client* certificate:

```
$ mkdir $HOME/certs
$ cd $HOME/certs
$ cp $HOME/n6/etc/ssl/* .
$ ./generate_certs.sh
```

**Create configuration file for RabbitMQ**

Create configuration file for broker: `/etc/rabbitmq/rabbitmq.config`. Config example is in `n6/etc/rabbitmq/rabbitmq.config`.

**Enable necessary plugins and restart the service**
```
# rabbitmq-plugins enable rabbitmq_management rabbitmq_management_agent rabbitmq_auth_mechanism_ssl rabbitmq_federation rabbitmq_federation_management rabbitmq_shovel rabbitmq_shovel_management
```

**Change some access permission details:**
```
# usermod -a -G dataman rabbitmq
# chmod 640 /home/dataman/certs/key.pem
# systemctl restart rabbitmq-server.service
```

**Check if the broker is working:** log-in in a web browser to the RabbitMQ web management interface:
```
https://localhost:15671

default user: guest
default password: guest
```

**Add users and permissions for *n6* components**
```
# rabbitmqctl add_user login@example.com n6component
# rabbitmqctl set_permissions -p / login@example.com ".*" ".*" ".*"
```
Note that `login@example.com` is the user provided in the `CN` field in the `generate_certs.sh` script.

[More information about RabbitMQ CLI management...](https://www.rabbitmq.com/management-cli.html)

## Basic `N6Core` configuration

To create configuration files required for `N6Core` components to work, run the command:
```
(n6-env)$ n6config
```

The configuration files should be created in `/home/dataman/.n6`.
```
(n6-env)$ ls /home/dataman/.n6/
```

### Communication with RabbitMQ

Edit the `/home/dataman/.n6/00_global.conf` file:
```
[rabbitmq]
host=localhost
url=%(host)s
port=5671
ssl=1
path_to_cert=~/certs
ssl_ca_certs=%(path_to_cert)s/n6-CA/cacert.pem
ssl_certfile=%(path_to_cert)s/cert.pem
ssl_keyfile=%(path_to_cert)s/key.pem
heartbeat_interval=30
heartbeat_interval_parsers=600
```

### Logging

Let's adjust logging configuration in `/home/dataman/.n6/logging.conf`, e.g.:

```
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

Edit `.n6/05_enrich.conf` to set proper recursive resolver and maxmind geoip:
```
[enrich]
dnshost=8.8.8.8
dnsport=53
geoippath=/usr/share/GeoIP
```

## MariaDB

The *n6* database stores data of events, client organizations etc. (In fact, under the hood, there are two separate MariaDB databases: the *events database* and the *auth database*.)

### Installation

```
# apt-get install software-properties-common dirmngr
# apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xF1656F24C74CD1D8
# add-apt-repository 'deb [arch=amd64,i386,ppc64el] http://mariadb.kisiek.net/repo/10.3/debian stretch main'
# apt-get update && apt-get install mariadb-server-10.3 mariadb-plugin-tokudb
```

### Configuration

Setup config in `/etc/mysql/my.cnf`. Config sample is in `n6/etc/sql/mariadb.cnf`.

*Schema*
Create databases and tables:
```
# mysql -p -u root < n6/etc/sql/create_tables.sql
```

Optionally create indexes:
```
# mysql -u root < n6/etc/sql/create_indexes.sql
```

Set root password:
```
# mysqladmin -p -u root password password
# mysql -p -u root -e 'update mysql.user set plugin=" " where User="root";flush privileges;'
```

**Adjust *n6* configuration files:**

`/home/dataman/.n6/21_recorder.conf`:

```text
[recorder]
uri = mysql://root:password@localhost/n6?unix_socket=/var/run/mysqld/mysqld.sock&charset=utf8&use_unicode=1
echo = 0
wait_timeout = 28800
```

`/home/dataman/.n6/09_auth_db.conf`:

```
[auth_db]
url = mysql://root:passsword@localhost/auth_db
```

(Note: here it is `url`, not `uri` as above.)

Run the following commands to create necessary auth database tables:
```
(n6-env)$ n6initialize_auth_db
```

Add the "super-user" organization (with one user) and some other basic data to the auth database:
```
(n6-env)$ n6populate_auth_db -F -i -t -s example.com login@example.com
```

**IMPORTANT:**
* ORG_ID (here: `example.com`) must match the `O=` field in the user's client certificate used for certificate-based  authentication to *n6* REST API and *n6* Portal.
* USER_LOGIN (here: `login@example.com`) must match the `CN=` field in the the user's client certificate used for certificate-based authentication to *n6* REST API and *n6* Portal.

## MongoDB

To install MongoDB do the following:

```
# apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
# echo "deb http://repo.mongodb.org/apt/debian stretch/mongodb-org/4.0 main" | tee /etc/apt/sources.list.d/mongodb-org-4.0.list
# apt-get update && apt-get install -y mongodb-org
```

Then run `mongo admin` and paste following (remember to use your password) to create users and create database for *n6* data
```
use admin;
db.system.version.remove({}) 
db.system.version.insert({ "_id" : "authSchema", "currentVersion" : 3 })

db.createUser({
  user: "admin",
  pwd: "password",
  roles: [
  {
    "role": "root",
    "db": "admin"
    },
  ]
});

```
Exit and log again: `mongo admin -u admin -p password` and paste following
```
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

### Configuration

**Adjust the *n6* Archiver configuration** `/home/dataman/.n6/02_archiveraw.conf`

```
[archiveraw]
mongohost = 127.0.0.1
mongoport = 27017
mongodb = n6
time_sleep_between_try_connect=5               ; time sleep(sek) between trying to reconnect.
count_try_connection=1000                                                                                
uri = mongodb://admin:password@localhost/?authSource=n6&authMechanism=SCRAM-SHA-1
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

Restart mongodb server by:

```
# service mongodb restart
```

## Apache

```
# apt-get install apache2 libapache2-mod-wsgi
```

Adjust some details:
```
# usermod -a -G dataman www-data
# mkdir /home/dataman/n6-env/.python-eggs
# chown dataman:www-data /home/dataman/n6-env/.python-eggs
# chmod 775 /home/dataman/n6-env/.python-eggs
```

Enable modules:
```
# a2enmod ssl
# a2enmod wsgi
# systemctl restart apache2
````

## *n6* REST API

In `n6/N6RestApi/n6-api.wsgi` place the following content:
```
from pyramid.paster import get_app, setup_logging
ini_path = '/home/dataman/n6/N6RestApi/production.ini'
setup_logging(ini_path)
application = get_app(ini_path, 'main')
```

Set up connections to the databases in `n6/N6RestApi/production.ini`:
```
sqlalchemy.url = mysql://root:password@localhost/n6
auth_db.url = mysql://root:password@localhost/auth_db
```

Copy the Apache2 config from `n6/etc/apache2/n6-api.conf` to `/etc/apache2/sites-available/n6-api.conf`.

Enable the site:
```
# a2ensite n6-api
# systemctl restart apache2
````

#### USAGE 
```
$ curl --cert cert.pem --key key.pem -k 'https://server_IP_or_FQDN:4443/search/events.json?time.min=2015-01-01T00:00:00'
```
(where `server_IP_or_FQDN` is the address of your Apache server)

## *n6* Portal

Install npm:
```
# curl -sL https://deb.nodesource.com/setup_8.x | bash -
# apt-get install -y nodejs
```

Edit the config file `n6/N6Portal/gui/src/config/config.json` and set the location of the *n6* Portal's backend API:
```
{
"baseURL": "https://your_ip_address_or_FQDN/api"
"authCookieName": "auth_tkt"
}
```

Install dependencies:
```
(n6-env)$ cd n6/N6Portal/gui
(n6-env)$ npm install
```

Build the GUI application:
```
(n6-env)$ npm run build
```

In `n6/N6Portal/n6-portal.wsgi` place the following content:
```
from pyramid.paster import get_app, setup_logging
ini_path = '/home/dataman/n6/N6Portal/production.ini'
setup_logging(ini_path)
application = get_app(ini_path, 'main')
```

Set up connections to the databases in `n6/N6Portal/production.ini`:
```
sqlalchemy.url = mysql://root:password@localhost/n6
auth_db.url = mysql://root:password@localhost/auth_db
```

Copy the Apache2 config from `n6/etc/apache2/n6-portal-api.conf` to `/etc/apache2/sites-availble/n6-portal-api.conf`.

Enable the `rewrite` module and the site:
```
# a2ensite n6-portal-api
# a2enmod rewrite
# systemctl restart apache2
````

The *n6* Portal should be accessible via `https://server_IP_or_FQDN/` (where `server_IP_or_FQDN` is the address of your Apache server).

## *n6* Admin Panel

Create the *n6* Admin Panel configuration files, making them accessible for the `www-data` user:

```
# mkdir /etc/n6
# chown root:www-data /etc/n6
# chmod 750 /etc/n6
# cat /home/dataman/.n6/09_auth_db.conf > /etc/n6/09_auth_db.conf
# cat /home/dataman/.n6/logging.conf > /etc/n6/logging.conf
# cat /home/dataman/n6/N6AdminPanel/n6adminpanel/admin_panel.conf > /etc/n6/admin_panel.conf
```

Then, run the following command:

```
$ python -c 'import os, base64; print(base64.b64encode(os.urandom(16), b"-_").decode())'
```

...and set the resultant random string as the value of the `app_secret_key` option in the `[admin_panel]` section of the `/etc/n6/admin_panel.conf` configuration file:

```
[admin_panel]
app_secret_key = HERE PASTE THE GENERATED RANDOM STRING
```

Copy the Apache2 config from `n6/etc/apache2/n6-adminpanel.conf` to `/etc/apache2/sites-available/n6-adminpanel.conf`.

Then enable the site:
```
# a2ensite n6-adminpanel
# systemctl reload apache2.service
```

The *n6* Admin Panel should be accessible via `https://server_IP_or_FQDN:4444/` (where `server_IP_or_FQDN` is the address of your Apache server).

**WARNING:** In this Admin Panel configuration there is no authentication! (So, especially, do not expose the site publicly!)

## Supervisor

Supervisor is a system for controlling process state under UNIX, useful to manage `N6Core` components.
```
# apt-get install supervisor
```

Setup config in `/etc/supervisor/supervisord.conf`. Config example is in `n6/etc/supervisord/supervisord.conf`.

Create dirs for configs and logs:
```
$ mkdir -p /home/dataman/supervisor/log /home/dataman/supervisor/programs
```

Restart supervisord:
```
# systemctl restart supervisor
```

Generate supervisor configs:
```
(n6-env)$ cd n6/etc/supervisord/
(n6-env)$ python get_parsers_conf.py
````

If you install *n6* in different virtualenv than recommended (i.e., other than `n6-env`) you have to make changes in all of the files in `n6/etc/supervisord/programs` with proper virtualenv PATH:
```
command=/home/dataman/<ENV_NAME>/bin/{program_command}
environment=PATH="/home/dataman/<ENV_NAME>/bin/"
```

Copy configs to supervisor config dir:
```
(n6-env)$ cp programs/*.conf ~/supervisor/programs/
```

Add reload configs:
```
(n6-env)$ supervisorctl
supervisor> update
```

Default commands in `supervisorctl`:
```
supervisorctl> help
```

## Working with the *n6* pipeline

![pipeline](pipeline.png)

* Run some collector to check data flow:

```
(n6-env)$ n6collector_spam404
```

* Login to the RabbitMQ web management panel to check message queues.
* Login to the *n6* Portal and query the database.
* Query the *n6* REST API.
