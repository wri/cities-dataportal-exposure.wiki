# Introduction

# Datasets

| Dataset | Source |  Data integration scripts | Data description | Data storage path | Format | Data exploration |
| ------ |------ |------ |------ |------ | ------ | ------ | 
| Administrative boundaries | geoBoundaries database| | [GeoLayers.Administrative boundaries](https://github.com/wri/cities-urbanshift/wiki/GeoLayers.Administrative-boundaries) |  [download from GCS](https://storage.googleapis.com/urbanshift/administrative_boundaries/v1/administrative_boundaries_urbanshift_cities.geojson) | `geojson` | |
| Amenities | Open Street Map |[integrate_amenity_data.ipynb](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/scripts/amenity/integrate_amenity_data.ipynb)| [GeoLayers.Amenity](https://github.com/wri/cities-urbanshift/wiki/GeoLayers.Amenity) |  [download from GCS](https://storage.googleapis.com/urbanshift/amenity/amenity_all_cities.geojson) |  `geojson` | |
| Amenities sectors | global covenant of mayor [GCRF](https://www.globalcovenantofmayors.org/our-initiatives/data4cities/common-global-reporting-framework/)| | [GeoLayers.Amenity](https://github.com/wri/cities-urbanshift/wiki/GeoLayers.Amenity) |  [download from GCS](https://storage.googleapis.com/urbanshift/amenity/param/osm_amenity_sectors.csv) |  `csv` | |
| Land Surface Temperature | Landsat |[integrate_lst_data.js](https://code.earthengine.google.com/5b00ea20c399c16c41c7c2ea98a08586?accept_repo=users%2Femackres%2FSCIP)| [GeoLayers.Land Surface Temperature](https://github.com/wri/cities-urbanshift/wiki/GeoLayers.Land-Surface-Temperature) |  [download from GCS](https://storage.googleapis.com/urbanshift/lst/lst_Mean/lst-ARG-Mendoza.tif) |  `GeoTIFF` | |

## Administrative boundaries

Two data sources are used for collecting the administrative boundaries regarding the selected cities: the geoBoudnaries database and Open Street Map. 

## Amenities

### Amenity data
Amenity data is provided by Open Street Map and collected by the mean of the [Overpass API](https://python-overpy.readthedocs.io/en/latest/introduction.html). OpenStreetMap's [free tagging system](https://wiki.openstreetmap.org/wiki/Tags) allows the map to include an unlimited number of attributes describing each feature. These tags are represented in *key: value* structure. The *key*, is used to describe a topic, category, or type of feature (e.g., highway or name). The *value* provides detail for the key-specified feature. For example, school features can be tagged with `key = amenity and value = school`.

For each city, we collected the location and attributes of available amenities situated within the city boundary. The data is stored in Google Cloud Storage bucket. 

### Sector categories

In order to provide exposure indicators by sector, we associated each amenity with a sector name based on the sector taxonomy provided by the CRF document of GCOM. This mapping between the amenities and sector categories is provided by the mean of a mapping file stored in the datalake.

## Land Surface Temperature (LST)

Land Surface Temperature estimation within the city boundary is based on Landsat data. In order to collecte this data, we used an open source library provided by `Sofia L. Ermida` based on the Google Earth Engine ([Link to the artilce](https://www.mdpi.com/2072-4292/12/9/1471)). The following parameters are used for collecting LST data for each city:
 
``` js
var satellite = 'L8';
var date_start = '2018-03-01';
var date_end = '2021-04-30';
var month_start = 6;
var month_end = 9;
var use_ndvi = true;
```


