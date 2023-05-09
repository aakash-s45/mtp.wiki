Welcome to the MTP wiki!

## About the Project

## Repositories
* [MTP Pathfinding Algorithm](https://github.com/aakash-s45/mtp)
* [Multiplatform App - Flutter Code](https://github.com/aakash-s45/mtp-flutter-app)
* [Web-App - Hosted on Github Pages](https://github.com/aakash-s45/mtp-web-app)


### Different type of data and their sources
* [ESA WorldCover 10m v100 (.tif)](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100)
* [NASA SRTM Digital Elevation 30m (.tif)](https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003)
* OpenStreetMap Data [geofabrik (.pbf)](https://download.geofabrik.de/asia/india/northern-zone.html), [bbbike (.pbf)](https://extract.bbbike.org)
* [WWF HydroSHEDS Free Flowing Rivers Network v1 (.tif)](https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_v1_FreeFlowingRivers)
* [Topographic Prominence (.csv)](https://www.andrewkirmse.com/prominence)



### How to download data?
* Elevation data and landcover data can be easily download using the attached script. Run the script using the Google Earth Engine web editor. This script saves the elevation data to your google drive in GeoTIFF raster (.tif) format.
> Note: If it asks for scale, use 30 m/px

```

// To download landcover data, change the dataset
var dataset = ee.Image('USGS/SRTMGL1_003');

// Visualise the elevation data using Google Earth Engine
var elevation = dataset.select('elevation');
var slope = ee.Terrain.slope(elevation);
Map.setCenter(79.36002854900923,30.392200245005014, 6);
Map.addLayer(slope, {min: 0, max: 60}, 'slope');

// bounding box to download data
var bbox = ee.Geometry.BBox(74.91762312044898, 30.230440353741923, 80.08203768885211, 33.53264733816528);
print(bbox, 'bbox'); 
Map.addLayer(bbox, {color: 'green'})

// Export data to google drive
Export.image.toDrive({
  image: dataset,
  description: 'bbox_elevation_data',
  region: bbox,
  fileFormat: 'GeoTIFF',
  formatOptions: {
    cloudOptimized: false
  },
  maxPixels: 1e12
});
```

* OpenStreetMap road network can be downloaded directly in form of binary file (.pbf) using given links. After downloading the road network, first it is converted to GeoPandas Dataframe and then it is merged to the landcover raster image using Python libraries `Osmium` and `Rasterio`. Code for conversion and merge is available [here](https://github.com/aakash-s45/mtp/blob/main/road_conversion.py)

* To download water dataset, use the code given below:

```
var dataset = ee.FeatureCollection('WWF/HydroSHEDS/v1/FreeFlowingRivers');

// Paint "RIV_ORD" (river order) value to an image for visualization.
var datasetVis = ee.Image().byte().paint(dataset, 'RIV_ORD', 2).toDouble();

var visParams = {
  min: 1,
  max: 10,
  palette: ['08519c', '3182bd', '6baed6', 'bdd7e7', 'eff3ff']
};

var bbox = ee.Geometry.BBox(74.91762312044898,33.53264733816528,80.08203768885211,30.230440353741923);
print(bbox, 'bbox'); 
Map.addLayer(bbox, {color: 'red'})

Map.setCenter(75.34574529788281,33.36253133691491, 9);
Map.addLayer(datasetVis, visParams, 'Free flowing rivers');
Map.addLayer(dataset, null, 'FeatureCollection', false);


Export.image.toDrive({
  image: datasetVis1,
  description: 'water_dataset',
  region: bbox,
  fileFormat: 'GeoTIFF',
  formatOptions: {
    cloudOptimized: false
  },
  maxPixels: 1e12
});
```

* Topographic Prominence data can be easily downloaded from the given link in .csv format. This file contains the data of the whole world. We have sampled only the peaks which lies in our elevation and landcover dataset. Code to sample these peaks is given below: 
```
import pandas as pd
from shapely.geometry import box, Point

# bounding box (left, bottom, top, right)
bbox = [74.91762312044898, 30.230440353741923, 80.08203768885211, 33.53264733816528]
input_file = "PATH_TO_CSV_FILE"
output_file = "PATH_TO_OUTPUT_CSV_FILE"

df = pd.read_csv(input_file)


# drop rows for which the latitude and longitude does not lie inside the bounding box
df = df[(df['latitude'] >= bbox[1]) & (df['latitude'] <= bbox[3]) & (df['longitude'] >= bbox[0]) & (df['longitude'] <= bbox[2])]
# add a new column at the last containing prominence in meteres
df['prominence_m'] = df['prominence'] * 0.3048

df = df.reset_index(drop=True)
df.to_csv(output_file, index=False)

```  


### How to deploy Flask API & fetch data?
### How to build flutter app?
### How to use web-app