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
|Cloud phase small roi| Clara 3.0 | CM SAF WUI | one batch 2015-06-01-2025-05-31 | downloaded |
|Cloud phase large roi| Clara 3.0 | CM SAF WUI | one batch 2015-06-01-2025-05-31 | to be ordered |
|Cloud base height small roi| Clara 3.0 | 15 min | CM SAF Web user interface one batch 2015-2025 | to be ordered|
|Cloud optical thickness/Cloud water path small roi | Clara-3.0 | 15 min | CM SAF Web user interface: one batch | downloaded |
|Cloud optical thickness/Cloud water path large roi | Clara-3.0 | 15 min | CM SAF Web user interface: one batch | to be ordered|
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

# Meeting Notes