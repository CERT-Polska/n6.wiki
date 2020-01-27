# n6 application on docker

Run the latest version of n6 with Docker and Docker Compose.
It will give you the ability to build and run system to collect, manage and distribute security information on a large scale.


## Requirements

- Docker - the newest version
- Docker Compose - the newest version
- Cloned repository


## Building environment

> Note: Make sure you are in n6 directory

To build [N6](https://github.com/CERT-Polska/n6) environment we use [Docker Compose](https://docs.docker.com/compose/), which ties layers respectively.

```bash
docker-compose build
```

The result of the process are ready-to-use docker images.
> Note: In case of errors, please create issue. Docker stack require all correctly built images.

Correct build will give similar output to below:

```bash
$ docker images | grep n6
n6_mysql            latest              a34ee42c8e58        20 minutes ago      376MB
n6_rabbit           latest              841d42d17010        20 minutes ago      181MB
n6_web              latest              1f219d032515        21 minutes ago      1.39GB
n6_worker           latest              ec6c16c8bee5        22 minutes ago      1.23GB
n6_base             latest              1263daaf01e0        22 minutes ago      1.23GB
```

Image:

- `n6_worker` - python environment with n6 app
- `n6_mysql` - normalized database MariaDB
- `n6_rabbit` -  message broker
- `n6_web` - RestAPI, poral, admin panel

Other image that we also use:
- `mongo:4.2` - database archive MongoDB

By default, the stack exposes the following ports:

- 80 - redirects to 443
- 443 - n6 Portal
- 4443 - n6 REST API
- 4444 - n6 Admin Panel
- 15671 - RabbitMQ Management

> Note: Make sure that all ports are not used by your local computer.
> If port is used by other services, please change it in docker-compose.yml file.

## Running system

To start n6 enviroment

```bash
docker-compose up
```

Give docker a few minutes to initialize.

> Add the -d flag to run in background (detached mode)

### First startup

At first run you have to create database tables and schema. To create database tables run:

```bash
$ docker-compose run worker n6create_and_initialize_auth_db -D
...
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

Here you go! N6 is ready to use. Below there are some steps, how to get into n6.

### Import Example Data

Create example user with organization:

```bash
$ docker-compose run worker n6populate_auth_db -F -i -t -s example.com login@example.com
```

> **Warning**! If it's your first try with *n6*, then create user exactly with same credentials as above.
> Currently docker setup uses certificates generated exactly for user `login@example.com` and
> organization `example.com` 


To see results restart `apache2`:

```bash
$ docker-compose exec web apache2ctl restart
```

Login admin panel in browser `localhost:4444/org`. Look onto the tabs: `org`, `user`, `source`, `subsources`.
There should be created some records.

Using your browser, go into preferences -> certificates and import our example certificate
from `etc/ssl/generated_certs/ImportMeToWebBrowser.p12`

This certificate allows you to login into the `n6gui` panel at `https://localhost`.

## Working with docker environment

Start `worker` container in interactive mode

```bash
$ docker-compose exec worker bash
```

Container `worker` is used in daily work. First look at container economy:

```bash
$ ls -l
drwxr-xr-x 3 dataman dataman     4096 Jan 27 10:18 certs
-rwxr-xr-x 1 dataman dataman       80 Jan 27 10:19 entrypoint.sh
drwxr-xr-x 1 dataman dataman     4096 Jan 27 10:18 env
drwxr-xr-x 1 dataman dataman     4096 Jan 27 10:22 logs
drwxr-xr-x 1 dataman dataman     4096 Jan 27 10:19 n6
-rw-r--r-- 1 dataman dataman 39026234 Jan 27 10:19 node_modules.tar.gz
drwxr-xr-x 1 dataman dataman     4096 Jan 27 10:22 supervisord
drwxr-xr-x 2 dataman dataman     4096 Jan 27 10:17 tmp
```

Some files and directories are worth talk: 

- **entrypoint.sh** file wraps your command by adding python environment. It's used
  on every run and execution image `worker`. Example, we can run collector in two ways:
  - `docker-compose run worker n6collector_spam404`
  - `docker-compose run worker bash` and then `./entrypoint.sh n6collector_spam404`

- **certs** directory is used to fast setup authentication with other services. Those
  certs are used by `rabbitMQ`, `n6RestApi`, `n6Gui`, `apache2`. This cert is generated
  by script `n6/etc/ssl/generate_certs.sh`. Directory `certs` contains only one cert
  attached to `CN=login@example.com` and `O=example.com`.
  
  **Those certs have been generated in purpose to demonstrate and example usage.
  Using those certificates are strongly discouraged in production environment.**

- **logs** directory we keep logs written by *n6* components. Every collector, parser
  or other *n6* component will log here.
  
  **This directory will be lost on every container stop. Use docker `volumes` to make
  directory persistent.**

- **supervisord** contains configs and directory `programs` contains
  list of `n6` components and parses that will run upon `supervisord`. You are free to `volume`
  `programs` directory and append more parsers!
  
- **n6** is cloned repository. Environment has been installed under development conditions
  so you can `volume` directly this directory with locally cloned *n6*. Every change in parser,
  collector will be available instantly on every `docker-compose run <n6parser/collector/etc>`.
  This is easiest way to run *n6* in `developer` setup, 


## Supervisord

> This setup requires running `docker-compose up`

Run `supervisorctl` to see status of all n6 components

```bash
$ docker-compose run worker supervisorctl -c supervisord/supervisord.conf
n6aggregator                         RUNNING   pid 63, uptime 0:24:12
n6archiveraw                         RUNNING   pid 62, uptime 0:24:12
n6comparator                         RUNNING   pid 70, uptime 0:24:12
n6filter:n6filter_00                 RUNNING   pid 68, uptime 0:24:12
n6log_std                            RUNNING   pid 90, uptime 0:24:11
n6parser_abusechfeodotracker201908   RUNNING   pid 65, uptime 0:24:12
n6parser_abusechsslblacklist201902   RUNNING   pid 64, uptime 0:24:12
n6parser_abusechurlhausurls202001    RUNNING   pid 69, uptime 0:24:12
n6parser_zonehrss                    RUNNING   pid 66, uptime 0:24:12
n6recorder                           RUNNING   pid 71, uptime 0:24:12
```

Running the n6 container initializes and starts process implemented with supervisor.

Running components via supervisor works as daemon process. Parsers are utilize for create RabbimMQ queues.

In interactive mode type in bash `n6+TAB` to presents all available components.
When application is running and need to know, how it works, launch one of the collectors: `n6collector_abusechfeodotracker`

```bash
$ docker-compose run worker bash
$ curl --cert certs/cert.pem --key certs/key.pem -k 'https://web:4443/search/events.json?time.min=2015-01-01T00:00:00'
```

will manual retrieve data in interactive mode

**Checking availability services and watching system**

RabbitMQ - Internet browser. URL (`https://localhost:15671/`)
- Login: guest
- Password: guest

n6 Admin Panel: (`https://localhost:4444/org/`)

n6 portal: https://localhost/
- username: login@example.com
- organization: example.com
- password: aaaa

Checking RestAPI status (`https://localhost/api/info`)

Additional tools:

Robomongo - client GUI MongoDB

    Connection:
        - name: any ex. "n6-open"
        - address: localhost
        - port: 27017
    Autentication:
        - database: n6 or admin
        - username: admin
        - password: password
        - auth mechanism: MONGODB-CR

Interactive mode:

    `docker-compose exec mongo bash`
    `mongo --host mongo n6 -u admin -p password`

Mysql - client GUI sql

    Mysql workbench:
        Connection name: any ex. "Local n6 instance"
        Connection method: Standard TCP/IP
        Hostname: localhost
        Port: 3306
        Username: root

Interactive mode:

    docker-compose exec mysql bash
    mysql --host mysql --user root -ppassword

## Shutdown and clean up

`docker-compose down --rmi all -v` -  stop and remove all containers, network bridge and docker images
