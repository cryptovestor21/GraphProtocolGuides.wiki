# Summary
This guide provides instructions for:
* Installing Postgres on Ubuntu 20.04
* Configuring an indexing database for use with Graph
* Configuring an agent database for use with the Graph agent and service
* Making sure the database is accessible on the local network

## Acknowledgements and Disclaimer
The contents of this guide has been pulled together from a variety of sources. It has been tested on Ubuntu Server 18.04 and 20.04. Your mileage may vary. Most of the Postgres install detail has been pulled from koen84's install scripts - https://github.com/koen84/Graph-tools/blob/master/install/postgres.sh

## Prerequisites
This guide is not intended for absolute beginners. It assumes some knowledge of using a linux terminal. Before you get started you will need to have your Ubuntu server instance up and running and up to date. Your server will require an internet connection. This guide assumes that you are logged into the server using a non-root account with SUDO access. Security will not be covered in this guide.

Additional packages that may need to be installed:
gnupg - `sudo apt-get install gnupg`


# Install Postgres
Firstly, add the Postgres repo to package sources

`sudo su -c "echo 'deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main' > /etc/apt/sources.list.d/pgdg.list"`

```wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add - && sudo apt-get update && sudo apt-get install -y postgresql```

If the install is successful you should see a confirmation message:

```
Success. You can now start the database server using:

    pg_ctlcluster 13 main start
```

## Configure the postgres database user
`sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'changeme';"` Set the password "changeme" as you see fit and make a note of it

## Create databases
`sudo -u postgres createdb graph-node`

`sudo -u postgres createdb graph-agent`

## Configure Postgres for remote access




