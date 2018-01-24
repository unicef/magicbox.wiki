All MagicBox projects and repositories underneath the UNICEF GitHub organization are listed here. To learn more about each project, see either the [main MagicBox wiki page](https://github.com/unicef/magicbox/wiki) or the README in each repository.

| Repository | Description | Maintainers |
|------------|-------------|-------------|
| [unicef/aggregate_rasters_by_admin](https://github.com/unicef/aggregate_rasters_by_admin) | | [@mikefab](https://github.com/mikefab) |
| [unicef/aggregate_raster_by_shapefile](https://github.com/unicef/aggregate_raster_by_shapefile) | | [@mikefab](https://github.com/mikefab) |
| [unicef/aggregate_airport_mobility](https://github.com/unicef/aggregate_airport_mobility) | Aggregate Amadeus mobility data by administrative boundary to produce CSV output | [@mikefab](https://github.com/mikefab), [@carloscdias](https://github.com/carloscdias) |
| [unicef/assign_admins_to_airports](https://github.com/unicef/assign_admins_to_airports) | Given airports with incorrect administrative boundaries, query and check against Google API for location data and create CSV output for corrected administrative boundaries | [@mikefab](https://github.com/mikefab) |
| [unicef/coordinates_to_admin_id_server](https://github.com/unicef/coordinates_to_admin_id_server) | API that takes latitude/longitude pairs, and returns an ID and metadata for the administrative boundaries they're located within | [@mikefab](https://github.com/mikefab) |
| [unicef/magicbox](https://github.com/unicef/magicbox) | Documentation and other general resources related to MagicBox | [@mikefab](https://github.com/mikefab) |
| [unicef/magicbox-open-api](https://github.com/unicef/magicbox-open-api) | API to serve open data aggregated by administrative boundaries | [@mikefab](https://github.com/mikefab) |
| [unicef/maps](https://github.com/unicef/maps) | | [@mikefab](https://github.com/mikefab), [@ayanez17](https://github.com/ayanez17) |

## Proposed renames

We want to better unify the above repos under MagicBox. Per Evan's feedback, this is a list of proposed renames.

* [unicef/aggregate_rasters_by_admin](https://github.com/unicef/aggregate_rasters_by_admin/settings): **magicbox-aggregate-raster-admin**
* [unicef/aggregate_raster_by_shapefile](https://github.com/unicef/aggregate_raster_by_shapefile/settings): **magicbox-aggregate-raster-shapefile**
* [unicef/aggregate_airport_mobility](https://github.com/unicef/aggregate_airport_mobility/settings): **magicbox-aggregate-mobility**
* [unicef/assign_admins_to_airports](https://github.com/unicef/assign_admins_to_airports/settings): **magicbox-admins-to-airports**
* [unicef/coordinates_to_admin_id_server](https://github.com/unicef/coordinates_to_admin_id_server/settings): **magicbox-latlon-admin-server**
* [unicef/download-shapefiles-from-gadm](https://github.com/unicef/download-shapefiles-from-gadm/settings): **magicbox-download-shapefiles**
* [unicef/import-shapefiles-to-postgres](https://github.com/unicef/import-shapefiles-to-postgres/settings): **magicbox-import-shapefiles**
* [unicef/magicbox](https://github.com/unicef/magicbox): _no change_
* [unicef/magicbox-open-api](https://github.com/unicef/magicbox-open-api): _no change_
* [unicef/maps](https://github.com/unicef/maps/settings): **magicbox-maps**