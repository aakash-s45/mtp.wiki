The two major functions available are [_astarSearch()_](https://github.com/aakash-s45/mtp/blob/532e6d9eabe1381bb602fc9d8011e5228d5ecfd7/astar.py#L31) and [_dijkstraToRoad()_](https://github.com/aakash-s45/mtp/blob/532e6d9eabe1381bb602fc9d8011e5228d5ecfd7/dijkstra.py#LL97C5-L97C21). 

The theoretical explanation behind these functions can be found in the [report](https://www.overleaf.com/project/6459ff3cd80a7957dcef6441).


### astarSearch()
`astarSearch(elevation_map, landcover_map, src_latIdx, src_lonIdx, des_latIdx, des_lonIdx, alpha=0, h_weight=0, res=30, slope=30)`

This function takes both source coordinates and destination coordinates, and applies the A* search algorithm to return two outputs: distFromSrc and parentMat.

### dijkstraToRoad()
`dijkstraTillRoad(elevation_map, landcover_map, src_latIdx, src_lonIdx, alpha=0, h_weight=0, res=30.0, slope = 30)`

This function takes only the source coordinates, and then applies the dijkstra search algorithm till it finds a Road. 

It returns t three outputs outputs: distFromSrc and parentMat, and the (dest_latIdx, dest_lonIdx).


 

