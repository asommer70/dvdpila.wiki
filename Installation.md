# Overview

DVD Pila! is a [Ruby on Rails](http://rubyonrails.org/) application and there are many ways to run a Rails application in a production environment.  This guide will cover serving a Rails app with [Apache](http://httpd.apache.org/) and [Passenger](https://www.phusionpassenger.com/) with a [PostgreSQL](http://www.postgresql.org/) backend.

This guide covers installing DVD Pila! on a server running Ubuntu Server 14.04 LTS.  You can also run DVD Pila! on an Ubuntu workstation using the same commands and configurations.

There are some great guides for installing Ruby, Rails, and Passenger and here is a [recent one](http://codepen.io/asommer70/blog/installing-ruby-rails-and-passenger-on-ubuntu-an-admin-s-guide) that is the basis for this page.  Please read through the [post](http://codepen.io/asommer70/blog/installing-ruby-rails-and-passenger-on-ubuntu-an-admin-s-guide) for more explanation of the commands listed here.

# Installing Ruby

## rbenv

```
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source .bashrc
type rbenv
```

## ruby-build

```
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
rbenv install -l
```

## Ruby

```
sudo apt-get install curl build-essential zlib1g-dev libssl-dev nodejs
rbenv install 2.2.2
rbenv versions
rbenv global 2.2.2
ruby -v
```

**Note:** Adjust the Ruby version number above to match the latest version you'd like to install.

## Ruby on Rails

Edit the **~/.gemrc** file if you'd like to skip installing local documentation for all your gems:

```
gem: --no-document
```

Install Rails:

```
gem install rails bundler
```

# DVD Pila! Installation

## Clone the Source Luke

```
git clone https://github.com/asommer70/dvdpila.git
```

* For more information on using git click [here](http://git-scm.com/book).

Or download the [release zip file](https://github.com/asommer70/dvdpila/releases) and extract it.  You know if you're not into the whole brevity thing.

## Setup the Database (where the data lives)

Setup the database, assuming you have a [PostgreSQL](https://help.ubuntu.com/community/PostgreSQL) server on [Ubuntu 14.04](http://www.ubuntu.com/download/server):

```
sudo -u postgres createdb pila
```

* Change the database name of *pila* to whatever you would like.

Edit */etc/postgresql/current/main/pg_hba.conf* (adjust *current* to the version of PostgreSQL) and add permission for a *pila_user* to access the *pila* database:

```
host    pila            pila_user            192.168.1.22/32         md5
```

* Change the IP address to the server running the DVD Pila! web app, and adjust the database and username if using different names.

Restart PostgreSQL:

```
sudo service postgresql restart
```

Add the *dvds* table schema to the database:

```
psql pila < dvdpila.sql
```

Use the *-h hostname* option if you cloned the source to a machine other than your database server.  You should now be able to use the *psql* utility to connect to the server and view information about the *dvds* table.

* For more information on [PostgreSQL](http://www.postgresql.org/docs/9.3/interactive/index.html).

## Config the Server (gotta tell it where the data lives)

Copy the *sample-config.cfg* file to *config.cfg*:

```
cp sample-config.cfg config.cfg
```

Edit the *config.cfg* file adjusting the database connection information for your environment:

```
[Database]
host: thehoick
db: pila
db_user: adam
db_pass: parks

[Server]
debug: true
upload_folder: static/images
allowed_ext: 'svg', 'png', 'jpg', 'jpeg', 'gif'
```

* **Note:** Using an IP address for the database host dramatically improved connection time over using a hostname, but a hostname does look better in a config file.

## Run the Web Server

This guide uses [Tornado](http://www.tornadoweb.org/en/stable/) to run the Flask server, and [upstart](http://upstart.ubuntu.com/) to keep things running.  There are other options for running servers, so please don't feel you have to make the same choices.

Edit the *upstart_dvdpila.conf* file changing the *exec* path to where you cloned/extracted the source:

```
exec /home/adam/work/dvdpila/tornado_server.py
```

Copy the *upstart_dvdpila.conf* file to */etc/init*:

```
sudo cp upstart_dvdpila.conf /etc/init/dvdpila.conf
```

Start the service:

```
sudo service dvdpila start
```

## And Bob's Your Uncle

If all goes well you should be able to reach your new DVD Pila! site at http://$servername:5000.