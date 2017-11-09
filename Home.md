# Welcome to the Magic Box wiki!

Magic Box serves various kinds of data, aggregated by administrative boundaries, that the data science team finds useful.

Currently available:
- Population
- Mosquito prevalence
- Epi case data

With these data sources you can create things like:

![Screenshot](https://github.com/unicef/magicbox-open-api/blob/master/public/images/pop_mos_epi_2.png)

- You can fetch data from the public API [here](http://magicbox-open-api.azurewebsites.net/docs)
- Read an [article](https://medium.com/@mikefabrikant/the-magic-box-wiki-a69e20a1dcfe) about it.
- Install the [API](https://github.com/unicef/magicbox-open-api/) locally. (It comes with test data, but you can continue with the instructions below to get most of the same data we use.)

### Get the tools we use to download and aggregate the data

- [Download shapefiles from gadm.org](https://www.github.com/unicef/download_shapefiles_from_gadm)

- [Import shapefiles to postgres](https://www.github.com/unicef/import_shapefiles_to_postgres)
- [Latitude longitude coordinates to admin ID server](https://www.github.com/unicef/coordinates_to_admin_id_server)
- Aggregate worldpop.org.uk population by admin
- Aggregate mosquito prevalence admin
- [Download Zika case data from Paho and aggregate by ISO week](https://github.com/unicef/get_zika_cases_from_paho)



