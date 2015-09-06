# Overview

DVD Pila! is a [Ruby on Rails](http://rubyonrails.org/) application and there are many ways to run a Rails application in a production environment.  This guide will cover serving a Rails app with [Apache](http://httpd.apache.org/) and [Passenger](https://www.phusionpassenger.com/) with a [PostgreSQL](http://www.postgresql.org/) backend.

This guide covers installing DVD Pila! on a server running Ubuntu Server 14.04 LTS.  You can also run DVD Pila! on an Ubuntu workstation using the same commands and configurations.

There are some great guides for installing Ruby, Rails, and Passenger and here is a [recent one](http://codepen.io/asommer70/blog/installing-ruby-rails-and-passenger-on-ubuntu-an-admin-s-guide) that is the basis for this page.  Please read through the [post](http://codepen.io/asommer70/blog/installing-ruby-rails-and-passenger-on-ubuntu-an-admin-s-guide) for more explanation of the commands listed here.

# Installing Ruby, Ruby on Rails, and Other Pre-Requisites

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

# Setup the Database (where the data lives)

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

* For more information on [PostgreSQL](http://www.postgresql.org/docs/9.3/interactive/index.html).

# DVD Pila! Installation

## Clone the Source Luke

```
git clone https://github.com/asommer70/dvdpila.git
```

* For more information on using git click [here](http://git-scm.com/book).

Or download the [release zip file](https://github.com/asommer70/dvdpila/releases) and extract it.  You know if you're not into the whole brevity thing.

## Install Rails gems

DVD Pila! relies on several libraries distribute through Ruby gems and managed by *bundler*. In the root directory of **dvdpila** enter:

```
bundle install
```

If you are missing any build dependencies you should be able to install them with ```apt-get install```.

## Migrate the Database

Create the tables in the database with:

```
bin/rake db:migrate RAILS_ENV=production
```

# Install Passenger

## Install Apt Repo

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7
sudo apt-get install apt-transport-https ca-certificates
```

Create a new *apt-sources* file in **/etc/apt/sources.list.d/passenger.list** with the contents of:

```
# Ubuntu 14.04
deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main
```

Adjust file permissions:

```
sudo chown root: /etc/apt/sources.list.d/passenger.list
sudo chmod 600 /etc/apt/sources.list.d/passenger.list
```

## Install the Passenger Package

```
sudo apt-get update
sudo apt-get install libapache2-mod-passenger
```

Restart Apache:

```
sudo service apache2 restart
```

## Configure Passenger

Edit **/etc/apache2/mods-available/passenger.conf** to match:

```
<IfModule mod_passenger.c>
    PassengerRoot /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini
    PassengerDefaultRuby /home/$YOUR_HOME_DIRECTORY/.rbenv/shims/ruby
 </IfModule>
```

The important option is the **PassengerDefaultRuby** configuration.  Passenger needs to know not to use the system version of Ruby, but the one installed with **rbenv**.

# Configure Apache

Create a config file for DVD Pila! **/etc/apache2/sites-available/dvdpila.conf** (or whatever you'd like to name your site) and add these config options:

```
<VirtualHost *:80>
  ServerName dvdpila
  DocumentRoot /var/www/dvdpila/public

  <Directory /var/www/dvdpila/public>
    Allow from all
    Options -MultiViews
    Require all granted
  </Directory>
</VirtualHost>
```

Enable the new site and restart Apache:

```
sudo a2ensite dvdpila.conf
sudo service apache2 restart
```

## And Bob's Your Uncle

If all goes well you should be able to reach your new DVD Pila! site at http://dvdpila (or wherever you set the *ServerName* directive in your Apache site config file).