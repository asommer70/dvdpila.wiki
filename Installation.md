# Prerequisites Installation

Install Flask:

```
sudo pip install Flask
```

* See the [Flask Installation](http://flask.pocoo.org/docs/installation/) documentation for additional options.

Install psycopg2:

```
sudo pip install psycopg2
```

* See the [PsycoPG documentation](http://pythonhosted.org//psycopg2/) for more info.

Install the Python duckduckgo library:

```
sudo pip install duckduckgo
```

* Click [here](https://pypi.python.org/pypi/duckduckgo2/0.2) for more information on the library.

If you want to use [Tornado](http://www.tornadoweb.org/en/stable/) to serve your production DVD Pila! install, install it with:

```
sudo pip install tornado
```

* Note: There are other ways to [deploy Flask apps](http://flask.pocoo.org/docs/deploying/) feel free to use whichever you'd like.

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