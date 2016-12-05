Welcome to the magicbox wiki!

#General Setup

##vm
    sudo apt-get update
    ssh-keygen -t rsa

### Installing GDAL/OGR on Ubuntu
    sudo add-apt-repository ppa:ubuntugis/ppa && sudo apt-get update
    sudo apt-get install gdal-bin

### Install nvm
    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash
### Install node
    nvm install 6
### Install java
    sudo add-apt-repository -y ppa:webupd8team/java   
    sudo apt-get update
    sudo apt-get -y install oracle-java8-installer

### Install ElasticSearch
    curl -L -O https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.4.1/elasticsearch-2.4.1.tar.gz
    tar -xvf elasticsearch-2.4.1.tar.gz
    cd elasticsearch-2.4.2/bin
    ./elasticsearch -d

### One time ingestion
#### [download_admin_shapefiles_and_upload_geojson_to_blob](https://github.com/unicef/download_admin_shapefiles_and_upload_geojson_to_blob)
- Downloads shapefiles for all countries from GADM.
- Converts each shapefile to admins 0 through 2 and uploads to blob.
    node app.js
- Imports admins to ElasticSearch (For aggegating mobility by airport to admin)

### [assign_admins_to_airports](https://github.com/unicef/assign_admins_to_airports)
- Assigns admin regions to airports
- by querying an api that takes lat/lon and returns an admin.
- Airport is then indexed by elasticsearch

### [latlon_to_admin server](https://github.com/unicef/latlon-to-admin)
- This is an api that takes latitude-longitude pairs, and returns an admin2 object
- It is used by [assign_admins_to_airports](https://github.com/unicef/assign_admins_to_airports)
- API endpoint: /api/coords/
- example: localhost:8080/api/coords/-9.302728,-47.285156,-18.907687, 29.154968

#Mobility

### [amadeus_fetcher](http://github.com/unicef/amadeus_fetcher)
- Migrates data from Amadeus sftp to azure blob storage.

### [aggregate_airport_mobility_by_admin](https://github.com/unicef/aggregate_airport_mobility_by_admin)

# Weather

### [IBM Weather Fetcher](https://github.com/unicef/ibm-weather-crawler)
- Fetches temperature, humidity, precipitation from start_date as set in config.
