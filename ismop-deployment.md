# Setting up an environment for ISMOP deployment

## Setting up the database

ISMOP uses GIS extensions to the PostgreSQL database backend. In order to enable deployment of ISMOP branches of Air, you need to add PostGIS to your postgresql installation. Here's the recommended way to do it (tested under Ubuntu 11.10 and 12.04).

**Important:** the following assumes that your DB backend is already set up as it would have been for VPH-Share deployments (i.e. that you already have PostgreSQL installed and that your local `config/` directory is properly configured to use this database).

PostGIS can be installed by apt-get; however for some reason the default packages do not work well with the latest version of PostGIS. Instead, you want to add a custom UbuntuGIS package repo to your package manager:

```
sudo apt-add-repository ppa:ubuntugis/ppa
```

NOTE (TG): this didn't work for me, I had to use a different repository: `deb http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu saucy main`

Now update your package list

```
sudo apt-get update
```

Now you need to install the correct version of PostGIS, which is dependent on your PostgreSQL version number. Run `psql --version` to find out which version you're running (it will likely be 9.1 or 9.3). Assuming version 9.1, type the following:

```
sudo apt-get install postgresql-9.1-postgis
```
NOTE (TG): again, in my case I had to install postgresql-9.1-postgis-2.1

This will install PostGIS extensions for your DBMS.

**Important**: Merely installing PostGIS is not enough - it needs to be *enabled* for your database. To check whether your installation has been successful, open the PostgreSQL console and connect to your development database:

```
psql <my_db_name>
```

Then type:

```
my_database=# CREATE EXTENSION postgis;
my_database=# CREATE EXTENSION postgis_topology;
```

These commands should execute successfully and add a bunch of tables to your selected DB. You do not need to run them every time you rebuild the local ISMOP DB since the codebase will include the appropriate migrations; they are useful, however, in testing whether you have managed to install PostGIS successfully.

## Setting up your environment

PostGIS requires two additional gems, `rgeo` and `activerecord-postgis-adapter`. These have already been added to the Gemfile but rgeo also requires the libgeos++-dev package, which is not installed by default on ubuntu. As a result, you need to install this package manually:

```
sudo apt-get install libgeos++-dev
```

...then make sure you update your local gems by running

```
bundle install
```

### Configuring the project

**Important note:** `activerecord-postgis-adapter` replaces the default PostgreSQL adapter for your Rails application. You will therefore need to set up a separate set of environments in the `config/database.yml` file. Here's a sample environment definition for a development instance of the ISMOP PostGIS database:

```
development_ismop:
  adapter: postgis
  encoding: utf8
  database: ismop_development
  pool: 5
  postgis_extension: postgis, postgis_topology
  username: <my_username>
  password: <my_password>
  schema_search_path: '"$user", public, topology'
  socket: /tmp/postgis.sock
```

You also need to update your `air.yml` file accordingly - add the following lines assuming your new environment is called `development_ismop`:

```
development_ismop:
  <<: *defaults
```

Now create the DB and run your migrations (substituting environment name as needed):

```
rake db:create RAILS_ENV=development_ismop
rake db:migrate RAILS_ENV=development_ismop
```

### Importing production data

You can import production dumps into your local database with pg_dump and pg_restore. To dump current DAP data (on production), type:

```
pg_dump -Fc dap_production > myfile.dump
```

Then, if you want to import the data locally, recreate your local DB and use `pg_restore`:

```
rake db:drop db:create
pg_restore -d dap_development --role=<your_local_username> myfile.dump &> pg_restore.out 
```