Welcome to the MTP wiki!

## About the Project

## Repositories
* [MTP Pathfinding Algorithm](https://github.com/aakash-s45/mtp)
* [Multiplatform App - Flutter Code](https://github.com/aakash-s45/mtp-flutter-app)
* [Web-App - Hosted on Github Pages](https://github.com/aakash-s45/mtp-web-app)


### Different type of data and their sources
> * [ESA WorldCover 10m v100 (.tif)](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100)
> * [NASA SRTM Digital Elevation 30m (.tif)](https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003)
> * OpenStreetMap Data [geofabrik (.pbf)](https://download.geofabrik.de/asia/india/northern-zone.html), [bbbike (.pbf)](https://extract.bbbike.org)
> * [WWF HydroSHEDS Free Flowing Rivers Network v1 (.tif)](https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_v1_FreeFlowingRivers)
> * [Topographic Prominence (.csv)](https://www.andrewkirmse.com/prominence)



### How to download data?
> Elevation data and landcover data can be easily download using the attached script. Run the script using the Google Earth Engine web editor. This script saves the elevation data to your google drive in GeoTIFF raster (.tif) format.


```
// To download elevation data 
var dataset = ee.Image('USGS/SRTMGL1_003');
var elevation = dataset.select('elevation');

var slope = ee.Terrain.slope(elevation);
Map.setCenter(79.36002854900923,30.392200245005014, 6);
Map.addLayer(slope, {min: 0, max: 60}, 'slope');

// bounding box to download data
var bbox = ee.Geometry.BBox(69.33658656724417,36.964887510231584,85.06900844224417,9.857469011202983);
print(bbox, 'bbox'); 
Map.addLayer(bbox, {color: 'green'})

Export.image.toDrive({
  image: dataset,
  description: 'india',
  region: bbox,
  fileFormat: 'GeoTIFF',
  formatOptions: {
    cloudOptimized: false
  },
  maxPixels: 1e12
});
```

### How to deploy Flask API & fetch data?
### How to build flutter app?
### How to use web-app