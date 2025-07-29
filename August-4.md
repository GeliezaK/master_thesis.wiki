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



## Challenges/Questions


## Next Steps
- [ ] merge Landsat, S5P and S2 and S2 harm images : 5-15 min interval 
- [ ] how much do cloud properties vary within 5-15 min interval (COD, cloud height)?
- [ ] upload DSM to GEE as asset: 1m resolution
- [ ] calculate shaded pixels with GEE: `zenith = ee.Image.constant(XX); azimuth = ee.Image.constant(YY); ee.Terrain.hillshade(dem, azimuth, zenith)`
- [ ] upload LUT to GEE as feature collection 



# Meeting Notes