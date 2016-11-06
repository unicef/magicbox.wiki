Welcome to the magicbox wiki!

# Admins

## Azure:
  - Storage account: adminregions
  - Container: gadm-version (2-8)

## Unique ID:
  - GADM 0 features: ID_0
  - GADM 1 features: ID_0, ID_1.
  - GADM 2, also has ID_0, ID_1, ID_2.
  - For unique id : country_ISO-ID_0-ID_1-ID_2-admin_name.downcased

## Shapefile sources:
- [GADM 2.8](http://biogeo.ucdavis.edu/data/gadm2.8/shp/)
- Colombia: [github](http://github.com/santiblanko/colombia.geojson)
  - ogr2ogr -f GeoJSON -t_srs crs:84 COL_2.geojson mpio.shp
  - Decided to replace GADM Colombia admins 1&2 with depto.shp(1) and mpio.shp(2)
    - ID_0: 53 (from GADM Colombia ID_0)
    - ID_1: properties.DPTO
    - ID_2: properties.WCOLGEN02_

## [download_admin_shapefiles_and_upload_geojson_to_blob](https://github.com/unicef/download_admin_shapefiles_and_upload_geojson_to_blob)
    node app.js
    node import_admins_elasticsearch.js

## [import_airports_to_docdb](https://github.com/unicef/import_airports_to_docdb)
  - Has 18+k airport geojson objects.