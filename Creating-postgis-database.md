## Creating postgis database for vector tile support

Create the database steps
open the terminal

```
sudo -u postgres psql
```

at the psql prompt create a database named gis and connect to it.

```
murray=# create database gis;
murray=# \connect gis 
```

add the postgis and hstore extension to the gis database

```
gis=# create extension postgis;
gis=# create extension hstore;
```

