The wiki explains how to test and use the algorithm!

## About the Project
Finding an optimal hikeable path from source to destination in a topographic map. One may characterise a hikeable route in many ways, e.g. by upper-bounding the gradient at every point along the route while minimising the length of the route. Preference can be given to roads while avoiding water bodies.

### Repositories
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

For the detailed instructions to download the datasets and then convert them to desired format, Checkout [this](https://github.com/aakash-s45/mtp/wiki/data) page

### Testing the functions:
There is a jupyter notebook available [here](https://github.com/aakash-s45/mtp/blob/532e6d9eabe1381bb602fc9d8011e5228d5ecfd7/main_notebook.ipynb) which can be used for testing without the involvement of any app. It contains the two main functions that are used in the app, with examples. More on these functions can be found in [this](https://github.com/aakash-s45/mtp/wiki/functions) page.
 

### How to deploy Flask API & fetch data?
Follow the instructions given on [this](https://github.com/aakash-s45/mtp/wiki/Deploy-Flask-API) page.


### How to build flutter app?

- To build the flutter, you should have Flutter SDK installed. To install Flutter SDK, checkout Flutter documentation [here](https://docs.flutter.dev/get-started/install).
- After installation of SDK, clone [mtp-flutter-app](https://github.com/aakash-s45/mtp-flutter-app.git) repository.
- Go to project directory `mtp-flutter-app`.
- In the terminal, run `flutter build apk --release` to build the android app.
- You can find your output apk inside the `build` folder.
- If you want to run app in debug mode, run `flutter run`

> Note: Before running the app, make sure API is running to serve the data to the app.

### How to use web-app
* Go to [mtp-web-app](https://aakash-s45.github.io/mtp-web-app/)