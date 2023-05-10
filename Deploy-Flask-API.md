## Deploy Flask API

* Clone the project.
* Before running the Flask API, you have to change the [PATH](https://github.com/aakash-s45/mtp/blob/main/config.yaml#L1) (path to data) variable in the `config.yaml`. You have to change the path to prominence data [csv file](https://github.com/aakash-s45/mtp/blob/main/config.yaml#L10) also. `PATH` directory should contain `data` directory. Inside this data directory, you can store the merged dataset GeoTIFF file.
* If you have downloaded the merged data (Elevation + Landcover + Road Network + River Network) you have to split to this data into tiles. To split data into smaller tiles, you have to set [SPLIT_DATA](https://github.com/aakash-s45/mtp/blob/main/config.yaml#L4) variable to `True` and then run `main_raster.py` or run the notebook available.
> Note: `SPLIT_DATA:True` is only for first run. After running the notebook or `main_raster.py ` you should set it to `False` again.
* There are few other parameters you can change in config.yaml. There is a config file available [here](https://github.com/aakash-s45/mtp/blob/main/config.yaml) for the reference.
* Install the requirements using `pip3 install -r /path/to/requirements.txt`, requirements.txt is available [here](https://github.com/aakash-s45/mtp/blob/main/requirements.txt).
* Go to the project directory and run `python3 ./app.py`. Now the Flask API is running. You can test that API is running or not, just go to `http://127.0.0.1:5000/`. It should show something like this: 

<img width="555" alt="image" src="https://github.com/aakash-s45/mtp/assets/75980718/e74dda35-43ac-4def-a0ab-25e877bf27d3">

* Now you can get data using POST request.
> Use the images attached below to know about the parameters for the POST request.
* /path 
<img width="611" alt="image" src="https://github.com/aakash-s45/mtp/assets/75980718/717f3866-9384-40fd-a5c3-0fe1723d9bbd">

* /to_road
<img width="612" alt="image" src="https://github.com/aakash-s45/mtp/assets/75980718/8b645be1-7b9d-4595-82d7-1cea2f37b3d3">

* /get_peaks
<img width="611" alt="image" src="https://github.com/aakash-s45/mtp/assets/75980718/2f8ed2ca-d4a3-4aaa-b2ec-454cae350119">
