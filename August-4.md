## Progress Update 

### DEM, DSM, DTM 

| Elevation model | Description |
|-----------|-----------|
|**DSM** | Lidar data, point cloud with elevation data from any surface: earth, trees, buildings,...|
|**DEM** | Bare-earth height, without trees, buildings etc |
|**DTM** | Either the same as DEM or in some countries (US) it means a 2D vector data set composed of regularly spaced points and contours of natural features |

--> DSM method of choice for shading of plants/buildings

### Satellite acquisition times

|**S2 Cloud Probability** (binary cloud mask)| **S2 Harmonized** (cloud type) | **S5P** (cloud properties) | **Landsat 7-9** (cloud mask & cloud type)|
|---------------------------------------|------------------|----------------|----------------------|
|<img width="713" height="468" alt="acquisition_time_sentinel" src="https://github.com/user-attachments/assets/6a8a90b3-4749-4728-8174-44f203b3c1f7" />|<img width="713" height="468" alt="s2_harmonized_acquisition_times" src="https://github.com/user-attachments/assets/956bd082-79e7-4c74-964c-aca232240fcf" />|<img width="704" height="468" alt="s5p_acquisition_times" src="https://github.com/user-attachments/assets/e976c1a6-0591-4c84-ac9c-2dc0a229fe85" />| <img width="713" height="468" alt="acquisition_time_l7_9" src="https://github.com/user-attachments/assets/9b206b8a-93c0-40f2-8913-33b3c19fa4a6" />|

### Merging satellite collections
- merge s2 cloud and s2 harm with 10 min interval achieves a maximum merge of all s2 harm images (the acquisition times should be the same because it's the same satellite but there might be a delay in the recording of the data - 10 minutes are needed to get the full collections to join) 
- Merge s2 and s5p collections based on 10, 15, 30 minute intervals gives the following number of combined observations: 10 min: 192, 15 min: 281 (7-28 per month), 30 min: 542 (15-55 per month) 
- average wind speed in Bergen is 6.5 m/s throughout the year, according to [Wikipedia](https://de.wikipedia.org/wiki/Windgeschwindigkeit) -> clouds travel on average 4, 6, 12 km at 10, 15, 30 minutes (with high variability)
- Final merged collection based on 15 min interval with 413 observations (376 unique dates), 

| Month     | Observations |
|-----------|--------------|
| January   | 20           |
| February  | 29           |
| March     | 37           |
| April     | 39           |
| May       | 38           |
| June      | 37           |
| July      | 35           |
| August    | 39           |
| September | 33           |
| October   | 37           |
| November  | 25           |
| December  | 7            |
| **Total** | **376**      |


## Challenges/Questions


## Next Steps
- [x] merge Landsat, S5P and S2 and S2 harm images : 5-15 min interval 
- [x] how much do cloud properties vary within 5-15 min interval (COD, cloud height)?
- [x] upload DSM to GEE as asset: 1m resolution
- [x] calculate shaded pixels with GEE: `zenith = ee.Image.constant(XX); azimuth = ee.Image.constant(YY); ee.Terrain.hillshade(dem, azimuth, zenith)`
- [ ] upload LUT to GEE as feature collection 
- [ ] input satellite image, LUT, DSM, get surface GHI 1m resolution 
- [ ] calculate monthly/seasonal averages
- [ ] downscaling analysis: read papers, devise method to downscale using the information available from high-resolution statistics




# Meeting Notes