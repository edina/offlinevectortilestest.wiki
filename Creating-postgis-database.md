## Creating and setting up postgis database for vector tile support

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

### Adding world water shape file to db

Download and extract water polygon from open street map
```
curl -O http://data.openstreetmapdata.com/water-polygons-split-3857.zip
unzip water-polygons-split-3857.zip 
```

switch to postgres user and import water

```
sudo -su postgres

shp2pgsql -I -s 3857 -g way water_polygons.shp water_polygons | psql -d gis
```

In the database gis using psql
```
murray=# \connect gis 
select UpdateGeometrySRID('', 'water_polygons', 'way', 900913);
```
updates the geometry srid

