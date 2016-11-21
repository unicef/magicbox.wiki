Welcome to the magicbox wiki!

## [sftp2blob](http://github.com/unicef/sftp2blob) (Azure)
- Migrates data from Amadeus to azure blob storage

## [download_admin_shapefiles_and_upload_geojson_to_blob](https://github.com/unicef/download_admin_shapefiles_and_upload_geojson_to_blob)
- Downloads shapefiles for all countries from GADM.
- Converts each shapefile to admins 0 through 2 and uploads to blob.
    node app.js
- Imports admins to ElasticSearch (For aggegating mobility by airport to admin)

## [assign_admins_to_airports](https://github.com/unicef/assign_admins_to_airports)
- Assigns admin regions to airports
- by querying an api that takes lat/lon and returns an admin.
- Airport is then indexed by elasticsearch
