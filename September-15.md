## Progress Update 
Workflow: 
1. Download satellite images locally to work with python for LUT lookup: Download only mixed sky type data, download +15 km east, +5 km west, + 100 km south. Download FROST/seklima data and Geostationary satellite data. 
1a. For each s2 image, export table with information: cloud cover (0-100%) from s2 cloud probability, viewing zenith angle (from s2 harm), viewing azimuth angle (from s2 harm).  
1b. Calculate hillshade in python.
2. ~~Map the clouds to cloud shadow pixels depending on solar zenith angle.~~ 
3. Map satellite images with geostationary measurements of COD, CBH aso. Perform lookups in LUT with COD, CBH, surface albedo etc. data from geostationary satellites
4. Validate GHI with ground measurements
5. Analyze variance: How much variance is attributed to cloud position, solar angle, terrain shading? --> How important is it to take spatial variability of clouds into account?
6. Comparison to model with one climatological cloud factor: Plot difference between models (substract one model from the other, showing where are the main differences that would not have been detected by the model with climatological factor).
6.5 Validate both models against ground measurements. 
6. Add OSM data : calculate how much solar energy may be produced
7. Neighborhood analyses: differences in solar energy potential of one neighborhood vs. another throughout the months.

### Order data 

|Parameter | Source |  Resolution | Batches | Status |
|---------|-------|---------|----------|------------|
|Cloud mask Large roi| Sentinel-2 | 5 days  | GEE one batch | to be downloaded |
|Cloud phase small roi| Clara 3.0 | 2/day | one batch 2015-06-01-2025-05-31 | downloaded |
|Cloud base height small roi| Clara 3.0 | 2/day | CM SAF Web user interface two batches 2015-06-01 until 2020-06-01, second batch 2020-06-02 until 2025-08-31 | batch 1 ordered, batch 2 to be ordered|
|Cloud optical thickness/Cloud water path small roi | Clara-3.0 | 2/day | CM SAF Web user interface: one batch | downloaded |
|Surface albedo Small roi | Clara 3.0 | pentad mean | CM SAF user interface: one batch | downloaded|

### Model outline: 
0. Sky type classification: clear (<= 1% cloud cover), mixed (1-99%), overcast (>= 99%) (LARGE ROI)
0. DEM --> shortwave_direct_correction or hillshade for given solar angle (SMALL ROI)
#### Clear
1. combine with SAL from geostationary satellites, get from LUT Direct_clear, Diffuse_clear (SMALL ROI Mean)
2. GHI = Direct_clear * sw_dir_cor + Diffuse_clear 
#### Overcast
1. combine with COT and CP (LARGE ROI Mean); CBH, SAL (SMALL ROI) from ground measurements/geostationary satellites. Get from LUT Direct_cloudy, Diffuse_cloudy
2. GHI = Direct_cloudy * sw_dir_cor + diffuse_cloudy 
#### Mixed
1. Calculate cloud shadow: get window in LARGE ROI. 
2. First draft: just take mean of small roi. Improvement: Cut COT, CP from LARGE ROI according to cloud shadow window. Downscale to fine resolution using linear interpolation.
3. Combine cloud mask with COT, CP, CBH, SAL from ground measurements/geostationary satellites. Get from LUT Direct_cloudy, Diffuse_cloudy, Direct clear, Diffuse clear. 
4. For each pixel: if clear: GHI = Direct_clear * sw_dir_cor + Diffuse_clear. Else if cloudy (cloud shadow): GHI = Direct_cloudy * sw_dir_cor + diffuse_cloudy 

### Enlarge ROI 
- For shadow computations, a larger ROI is needed because shadows are cast up to 90 km (extremely high clouds, extremely low sun) north and up to 10 km east/west 
<img width="928" height="683" alt="Bergen_roi_plus_shadow_region" src="https://github.com/user-attachments/assets/bb37d7cd-f242-4893-976e-01b1ebe88c48" />

- Notes on satellite imaging: Satellite takes multiple pictures over Bergen roi that have to be mosaiced into one image. The shots are taken within seconds of each other, so it is safe to assume that the satellite viewing angle between different shots within the roi does not differ a lot, since the satellite only moves a few seconds. Therefore, satellite viewing angles are assumed to be equal across the whole roi (even though it consists of several separate images that I stick together)

- Comparison of small and large ROI cloud cover: 

### Correlation  
- Correlation between `cloud_cover_small` and `cloud_cover_large`: **0.898**

<img width="600" height="600" alt="cloud_cover_scatter" src="https://github.com/user-attachments/assets/a9520469-57b2-46e2-a14e-f6365dd4d8ce" />


---

### Cloud Cover Statistics

| Metric                  | cloud_cover_small | cloud_cover_large |
|--------------------------|------------------:|------------------:|
| Count                   | 1141             | 1141             |
| Mean                    | 70.36            | 66.81            |
| Std                     | 36.18            | 34.58            |
| Min                     | 0.00             | 0.00             |
| 25%                     | 42.00            | 39.00            |
| 50% (Median)            | 91.00            | 80.00            |
| 75%                     | 100.00           | 98.00            |
| Max                     | 100.00           | 100.00           |

---

### Sky Type Classification

| Category     | Thresholds (Overcast >= 99.0, Clear <= 1) | Small ROI | % Small | Large ROI | % Large |
|--------------|------------------------------------------|----------:|--------:|----------:|--------:|
| Overcast     | >= 99.0                                    | 403       | 35.32%  | 274       | 24.01%  |
| Mixed        | 1.0 < x < 99.0                           | 656       | 57.49%  | 807 | 70.73%  |
| Clear        | <= 1.0                                  | 82        | 7.19%   | 60        | 5.25%   |
| **Total**    |                                          | 1141      | 100%    | 1141      | 100%    |

---

| Small ROI Cloud Cover  | Large ROI Cloud Cover |
|--------------------------|---------------------|
|<img width="1000" height="600" alt="s2_cloud_cover_small_roi_hist" src="https://github.com/user-attachments/assets/93a54c58-807f-438a-919a-35bdcd55ebef" /> | <img width="1000" height="600" alt="s2_cloud_cover_large_roi_hist" src="https://github.com/user-attachments/assets/87208d66-1b74-4278-b567-764ec3706870" /> |


#### Satellite viewing angles 
- decided to use mean satellite viewing angles (mean over whole granule) from S2 Harmonized collection in GEE
- Reasons: easy to access (pixel-wise access needs download of full s2 granules which are 1 GB per piece?), time limitations, offset to real location is at most +-200 m (SZA 50-85, AZI 160-180, CBH 1000-10000m) for a satellite viewing angle difference of +- 5 degrees (can be over 500m with +-10 degrees difference)

### Geostationary data 
- take mean values of small ROI as estimates because 1. CBH is generally the same across wide areas (hundreds and thousands of km). 2. CWP can differ within a few km, but since there is a 7 min lag between observations, it would be no more accurate to take the exact cutout of the region when taking shadow into consideration. The mean value over the small ROI is good enough. 3. CP: same reason as for CWP. 
- decide against geostationary data download, because: only 1 TB of data download possible per day -> 21 * 2 orders (min 41 day waiting time). There is no other way to access the data for such long time periods. Use Sentinel-5 instead.

#### Surface Albedo 
- take blue sky surface albedo (i.e. a "realistic" albedo which takes into account the fraction of direct light)
- Missing data in winter months because satellite takes only values with solar zenith angles of 70 or less


<img width="900" height="400" alt="blue_sky_albedo_median_full_time_series" src="https://github.com/user-attachments/assets/de74e3d8-ead0-40e5-9c02-6a3c7925ed37" />

<img width="900" height="500" alt="monthly_mean_albedo_comparison" src="https://github.com/user-attachments/assets/aa30aaec-3f25-4ec9-bec0-35a44146e8d7" />


## Challenges/Questions 

## Next Steps 
- [ ] read paper by [Müller and Scherer (2005)](https://journals.ametsoc.org/view/journals/mwre/133/6/mwr2927.1.xml?alreadyAuthRedirecting). Is this correction factor applicable to my thesis project? How does libradtran simulate GHI? 
- [ ] read [Horayzon paper](https://gmd.copernicus.org/articles/15/6817/2022/gmd-15-6817-2022.html) and learn about Horayzon package
- [x] read [tutorial about hillshadow computation](https://desktop.arcgis.com/en/arcmap/latest/tools/spatial-analyst-toolbox/how-hillshade-works.htm) in python --> only takes neighboring cells into account, does not cast shadow of mountains over longer areas
- [ ] if applicable, implement one of the above with python 
- [x] calculate [cloud shadow](https://medium.com/sentinel-hub/projecting-cloud-shadows-from-clouds-c2fd2263139d): add satellite zenith angle: get S2 zenith angle when it passes over Bergen 
- [x] test cloud shadow calculation with sample file
- [x] download geostationary satellite data 
- [ ] download full s2 dataset 
- see [Trello](https://trello.com/b/06HSOUgo/masterarbeit) 

# Meeting Notes
- Use cut off angle 5°, there will be complete darkness after that 
- shadow area is far too large: I did not take into consideration the curvature of earth 
- albedo in winter: either take value of april for winter months or just use one value for the whole year. Most values vary between 0.1 and 0.16, that's not a big difference and it does not matter much for this model. 