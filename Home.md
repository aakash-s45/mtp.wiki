The wiki explains how to test and use the algorithm!

## About the Project
Finding an optimal hikeable path from source to destination in a topographic map. One may characterise a hikeable route in many ways, e.g. by upper-bounding the gradient at every point along the route while minimising the length of the route. Preference can be given to roads while avoiding water bodies.


### Repositories
* [MTP Pathfinding Algorithm](https://github.com/aakash-s45/mtp)
* [Multiplatform App - Flutter Code](https://github.com/aakash-s45/mtp-flutter-app)
* [Web-App - Hosted on Github Pages](https://github.com/aakash-s45/mtp-web-app)
* [Link to web-app](https://aakash-s45.github.io/mtp-web-app/)


### Different type of data and their sources
* [ESA WorldCover 10m v100 (.tif)](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100)
* [NASA SRTM Digital Elevation 30m (.tif)](https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003)
* OpenStreetMap Data [geofabrik (.pbf)](https://download.geofabrik.de/asia/india/northern-zone.html), [bbbike (.pbf)](https://extract.bbbike.org)
* [WWF HydroSHEDS Free Flowing Rivers Network v1 (.tif)](https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_v1_FreeFlowingRivers)
* [Topographic Prominence (.csv)](https://www.andrewkirmse.com/prominence)
* [Map Tiles](https://opentopomap.org)


### Area of interest

<img width="800" alt="Area of interest" src="https://github.com/aakash-s45/mtp/assets/75980718/53533775-0484-41a7-b132-0382a3ccd978">

### How to download data?

For the detailed instructions to download the datasets and then convert them to desired format, Checkout [this](https://github.com/aakash-s45/mtp/wiki/data) page

### Testing the functions:
There is a jupyter notebook available [here](https://github.com/aakash-s45/mtp/blob/main/main_notebook.ipynb) which can be used for testing without the involvement of any app. It contains the two main functions that are used in the app, with examples. More on these functions can be found in [this](https://github.com/aakash-s45/mtp/wiki/functions) page.
 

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
1. Go to [mtp-web-app](https://aakash-s45.github.io/mtp-web-app/)
2. Select Start Point
<img width="950" alt="1" src="https://github.com/aakash-s45/mtp/assets/75980718/a4361649-2072-4f7e-b1bc-2b6f9a5fe7e7">

3. Select End Point
<img width="950" alt="2" src="https://github.com/aakash-s45/mtp/assets/75980718/7ec6f4ec-8eee-4f3f-b46b-679265191b87">

4. Click on Run Button to get Path
<img width="950" alt="3" src="https://github.com/aakash-s45/mtp/assets/75980718/175dabe0-6b86-45ef-98b2-b0d02b57ac76">

5. Delete points and path and select start point again
<img width="950" alt="4" src="https://github.com/aakash-s45/mtp/assets/75980718/02965a60-88b2-4fdc-abc9-fab1f8601a7f">

6. Click on Path to nearest road button
<img width="950" alt="5" src="https://github.com/aakash-s45/mtp/assets/75980718/83bc6764-672b-490b-9fe3-700d107fbf14">
<img width="950" alt="6" src="https://github.com/aakash-s45/mtp/assets/75980718/22e63bcd-5cfb-4292-bd19-839bccd2e6d2">

7. Click on a peak as shown below
<img width="950" alt="7" src="https://github.com/aakash-s45/mtp/assets/75980718/36f23b79-e4d1-4b60-9627-aa60ef6a82be">

8. Click on `Show path` to get path to nearest road 
<img width="950" alt="8" src="https://github.com/aakash-s45/mtp/assets/75980718/867a9b5a-5c37-4f4e-9eb3-108615bb97d6">
<img width="950" alt="9" src="https://github.com/aakash-s45/mtp/assets/75980718/a0ca3c85-e59a-439d-84b4-9d9648d625a5">

