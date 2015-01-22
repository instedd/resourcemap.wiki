**ATTENTION**: Please keep in mind that the easiest and preferred method for installation is [using the Debian package](Install & Update).

These are manual installation instructions for ResourceMap on Ubuntu. They have been tested on Ubuntu 14.04 (Trusty Tahr), but should work from 12.04 upwards.


## Prerequisites ##

Install the required distribution packages.

```bash
$ sudo apt-get update
$ sudo apt-get install build-essential git-core mercurial postfix mysql-server libmysqlclient-dev nodejs redis-server default-jre ruby ruby-dev libxml2-dev libxslt-dev
```

This command will install the MySQL database server, an SMTP server, Java (needed for Elasticsearch) and Redis. During installation Ubuntu will ask for the MySQL root password. You'll need to use it later.

ResourceMap needs at least Ruby version 1.9.1 to run (Ubuntu Precise and up should be ok). Check your Ruby version with the following command:

```bash
$ ruby -v
ruby 1.9.3p484 (2013-11-22 revision 43786) [i686-linux]
```

## Install Elasticsearch 1.0 ##

It is recommended to install the official Elasticsearch package for Debian/Ubuntu ([instructions here](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-repositories.html)).

```bash
$ wget -O - http://packages.elasticsearch.org/GPG-KEY-elasticsearch | sudo apt-key add -
$ echo "deb http://packages.elasticsearch.org/elasticsearch/1.0/debian stable main" | sudo tee /etc/apt/sources.list.d/elasticsearch.list
$ sudo apt-get update
$ sudo apt-get install elasticsearch
```

Configure Elasticsearch to automatically start on boot.

```bash
$ sudo update-rc.d elasticsearch defaults 95 10
$ sudo /etc/init.d/elasticsearch start
```


## Install Passenger ##

Passenger is the application container which will run the ResourceMap application. As with Elasticsearch it is recommended to install the official packages ([instructions here](https://www.phusionpassenger.com/documentation/Users%20guide%20Standalone.html#install_on_debian_ubuntu)).

```bash
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7
$ source /etc/lsb-release
$ echo "deb https://oss-binaries.phusionpassenger.com/apt/passenger $DISTRIB_CODENAME main" | sudo tee /etc/apt/sources.list.d/passenger.list
$ sudo apt-get update
$ sudo apt-get install passenger
```

## Install ResourceMap ##

### Create a user and group to run the application ###

```bash
$ sudo addgroup --system resource_map
$ sudo adduser --system --disabled-login --ingroup resource_map --no-create-home --home /opt/resource_map --shell /bin/false resource_map
```

### Checkout the sources ###

Create the installation directory with relaxed permissions (we'll fix them later) and checkout the sources.

```bash
$ sudo mkdir -p /opt/resource_map
$ cd /opt/resource_map
$ sudo chmod a+rw .
$ git clone https://github.com/instedd/resourcemap.git .
```

### Install Ruby gems for ResourceMap ###

Inside the application root path execute the following commands:

```bash
$ mkdir .bundle
$ export GEM_HOME=/opt/resource_map/.bundle
$ export GEM_PATH=
$ export RAILS_ENV=production
$ gem install bundler --no-ri --no-rdoc
$ ln -s ../.bundle/bin/bundle script/bundle
$ script/bundle install --deployment --without=development test
```

### Create the database ###

```bash
$ mysql -u root -p
```

Enter the root password for MySQL that you configured during installation.

```bash
mysql> CREATE DATABASE resource_map;
mysql> GRANT ALL ON resource_map.* TO resource_map@localhost IDENTIFIED BY '<DB_PASSWORD>';
mysql> FLUSH PRIVILEGES;
mysql> \q
```

Here `<DB_PASSWORD>` should be a new password for the `resource_map` user that the application will use to connect to the database.


### Configure ResourceMap ###

Edit `config/database.yml` and set the database connection username and password in the production environment:

```yaml
production:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: resource_map
  pool: 5
  username: resource_map
  password: <DB_PASSWORD>
```

Set the `host` option in `config/settings.yml` to the publicly visible hostname for the server. This name will be used in outgoing emails.


### Migrate the database and precompile static assets ###

```bash
$ script/bundle exec rake db:migrate RAILS_ENV=production
$ script/bundle exec rake assets:precompile
```


### Run the application manually ###

Try running the application manually now.

```bash
$ passenger start -e production -p 3000
```

If everything went well you should be able to access the application at `http://localhost:3000`. Hit Ctrl-C to stop the application.


### Tighten file permissions ###

```bash
$ sudo chmod 775 /opt/resource_map
$ sudo chown -R resource_map:resource_map /opt/resource_map
```

### Configure for automatic startup ###

Create the upstart configuration files. In these files replace HTTP_PORT with the port where the web application should run (eg. 80).

`/etc/init/resource_map-web.conf`:

```bash
start on starting resource_map
stop on stopping resource_map
respawn

chdir /opt/resource_map
env GEM_HOME=/opt/resource_map/.bundle
env HOME=/opt/resource_map
expect fork

script
  passenger start -e production -p HTTP_PORT --user resource_map
end script
```

`/etc/init/resource_map-worker.conf`:

```bash
start on starting resource_map
stop on stopping resource_map
respawn

chdir /opt/resource_map
env GEM_HOME=/opt/resource_map/.bundle
env RAILS_ENV=production
env HOME=/opt/resource_map
setuid resource_map
setgid resource_map

script
  script/bundle exec rake resque:work >> /opt/resource_map/log/worker.log 2>&1
end script
```

`/etc/init/resource_map-scheduler.conf`:

```bash
start on starting resource_map
stop on stopping resource_map
respawn

chdir /opt/resource_map
env GEM_HOME=/opt/resource_map/.bundle
env RAILS_ENV=production
env HOME=/opt/resource_map
setuid resource_map
setgid resource_map

script
  script/bundle exec rake resque:scheduler >> /opt/resource_map/log/scheduler.log 2>&1
end script
```

`/etc/init/resource_map.conf`:

```bash
start on runlevel [2345]
stop on runlevel [!2345]
```

Finally start all the services with:

```bash
$ sudo start resource_map
```

ResourceMap should now be running.
