## Progress Update

### Which approach to choose to model surface solar irradiance? 

|Approach | Description | Pros | Cons | 
|----------|------------|------|------|
|Create LUT using existing radiative transfer models (RTMs)| Use libRadtran clear sky and cloudy sky model (e.g. DISORT) to model cloud attenuation factor (CAF). Surface pixel has GHI = GHI_clear x CAF(COT, AOD, cloud phase, surface albedo ...) if satellite pixel is cloudy, else GHI = GHI_clear |+ was used in other studies e.g.Schallhart et al. (2008), Verdebout (2000), Verdebout (2004), Nikitidou et al. (2015) + use of existing, open-source code + how is this evaluated (not so good results in Schallhard et al (2008) and they needed to correct the CMFs later) + no need to estimate own CAFs --> only ~ 1000 images and 2 ground stations | - atmospheric profiles only for mid-latitudes and sub-arctic latitudes, might not be tailored to Bergen - not enough images to use this lookup table for further measurements because I need additional data from Sentinel-5P and the number of combined images are only ~250, not enough for climatologies -  |
|Create CAF LUT myself| Estimate the CAF for various conditions, e.g. cloud fraction, COT aso. Get ground GHI measurements from Florida and Flesland | + tailored CAFs to Bergen + was done in other studies and the results were ? + I can use fewer values, e.g. cloud fraction and cloud phase only, fix a certain cloud height per type (+ more observations (~ 2000) because I don't need to integrate with Sentinel-5P, - less accurate GHI estimation because data are missing) + better understanding of model, more data-driven, more self-made, fewer dependencies (no need to install software etc.)  + idea: use a ML CAF estimator with inputs: SZA, cloud type, cloud fraction, target: Ground CAF| - more effort, need to map satellite pixel to ground pixel - temporal gap between satellite measurement and ground measurement (1-10 mins) - not enough images, ~ 250-1000 if I integrate with Sentinel-5P, this might not give enough data for each value-combination of cloud fraction, cloud type, COT, surface albedo (e.g. 10 values for SZA, 8 values for cloud fraction, 2 for cloud type, 5 for COT, 2 for surface albedo gives 1600 classes -> not enough observations to fill in each class) --> If I calculate CAF myself I will HAVE to use fewer input parameters, e.g. only SZA, cloud type (opaque vs. cirrus) and cloud fraction (in oktas)|
|Use GHI model based on oktas only (Ehnberg and Bollen, 2005) | This is a model based on an empirical relationship between cloud cover and ground solar irradiance found in Nielsen et al (1981). The model parameters need to be estimated from ground measurements. Using satellite data, I might define a neighborhood for each ground pixel and then assign it a GHI value based on the cloud cover in this neighborhood. | + simple model, do not need satellite data at all to estimate model coefficients, and I have lots of data to estimate them + it has already been validated in a Scandinavian site (Göteborg) and showed good results + maybe there is a way to combine this with high-resolution satellite images? | - this will not account for the high-resolution of the satellites images. The point of this project is the high resolution and since the model relies on cloud cover only, I will not be able to model highly local spatial effects. |
|Combine satellite-derived CAF estimation and own CAF estimation | First, give the satellite data to e.g. the DISORT routine to get CAF values as CAF = clear sky/cloudy sky for various conditions. Then, get the CAF values again for ground stations as CAF_ground = clearsky_modeled/cloudy_GHI_ground, so get the measured CAF at the ground station as a reference to the one computed from satellite images. | + solid approach: combine modeled data and validate against ground measurements + possibly apply corrections afterwards + I need some kind of validation against ground data anyways because I have to check if the model is valid + was also done in Schallhart et al. (2008), Zagouras et al (2013) | - not enough data to validate this approach | 
|How to fix the "not enough data" problem: use monthly averaged COT, surface albedo etc. values instead of Sentinel-5P measurements | Take monthly averaged values from satellite data/meteorological data, put them into the model so I can take these parameters from the measurement times instead of from the satellit| + more data - I do not have to combine the images with Sentinel-5P, this will give me 2-4 times as many datapoints as when using Sentinel-5P + Sentinel-5P does not take a picture at exactly the same time as Sentinel-2 and Landsat anyways, there might be up to 2 hours time gap, so the measurements are not as exact anyways | - lower accuracy because values are not actually measured for the same day, but monthly averages|


- other ideas to reduce number of entries in LUT: monthly values for AOD, surface albedo, water vapor, combine COT, cloud height and cloud phase in one "cloud attenuation type" variable

### Cloudy Sky models


| Model | Description | Pros | Cons |
|-------|------------|------|-------|
| SMARTS (Simple Model of the Atmospheric Radiative Transfer of Sunshine)| | simple, fast| no cloud handling, large error at high SZA and high AOD |
| MODTRAN| | | - not open source, licensed | 
|6S (Second Simulation of a Satellite Signal in the Solar Spectrum)| | | not optimized for GHI modelling |
| MCARaTS / MYSTIC| Monte-Carlo solver, includes cloud 3D data and surface 3D data|+ accurate, high-res 3D modelling | - unrealistically long runtimes with 6 million pixels| 
| DISORT | | + was used in other studies similar to this, efficient to create lookup table | |


### Surface solar irradiance modelling
- Workflow on hilly terrain: apply topographic correction afterwards
1.  get diffuse and direct components of solar irradiance, add to LUT
1.  calculate CAF_diffuse and CAF_direct (and CAF_total), add to LUT
1.  Now model direct_cloudy = direct_clear * CAF_direct and diffuse_cloudy = diffuse_clear * CAF_diffuse 
1.  For each pixel, determine if it is shaded usind DEM. If so, set direct = 0 
1.  Else, direct = direct * cos(theta_i)
1.  diffuse = diffuse # assumed isotropic

### Cloud properties in Bergen 
![s5p_cloud_properties_descriptive_stats](https://github.com/user-attachments/assets/e713917e-4ead-4ef3-badd-fe4fb1dc8900)

- clustering cloud properties for LUT cloud profile generation: 
![s5p_cloud_properties_evaluate_num_clusters](https://github.com/user-attachments/assets/8ab103be-6474-4be9-aa1f-7840f24aed87)

- cluster description for k = 4

| Cluster | Cloud Base Height (m) | Vertical Extent (m) | Optical Depth | Size (points) | Description                          |
|---------|------------------------|----------------------|----------------|----------------|--------------------------------------|
| 0       | 1331.60               | 982.40               | 19.90          | 6195           | Mid-level, moderately thick clouds   |
| 1       | 256.26                | 426.99               | 12.41          | 544            | Low clouds, optically thin           |
| 2       | 3820.32               | 995.51               | 177.49         | 647            | High, very thick (deep cumulonimbus) |
| 3       | 5103.59               | 998.11               | 25.60          | 2614           | Very high clouds, moderate thickness |

- cluster visualization k=4
<img width="1000" height="800" alt="s5p_cloud_properties_visualize_clusters_k=4_3D" src="https://github.com/user-attachments/assets/5f5efadf-5363-4a77-a38a-4b8d19249b7e" />

- cluster description for k=9


| Cluster | Cloud Base Height (m) | Vertical Extent (m) | Optical Depth | Size (points) | Description                                 |
|---------|------------------------|----------------------|----------------|----------------|---------------------------------------------|
| 0       | 926.75                | 988.13               | 13.74          | 3769           | Very Low, thick clouds, low-moderate optical depth  (average clouds) |
| 1       | 264.27                | 124.50               | 7.80           | 193            | Low, very shallow and optically thin clouds |
| 2       | 7838.80               | 998.32               | 20.14          | 427            | Very high clouds, moderate thickness (cirrus?)       |
| 3       | 4018.34               | 997.20               | 221.20         | 343            | High, extremely optically thick clouds  (deep nimbocumulus)   |
| 4       | 2791.31               | 998.28               | 16.68          | 2018           | Mid-high clouds, moderate thickness         |
| 5       | 1477.60               | 992.31               | 70.04          | 827            | Low to mid-level clouds, thick   |
| 6       | 299.23                | 666.21               | 13.95          | 599            | Low clouds, medium thickness, low optical depth               |
| 7       | 4775.09               | 999.53               | 102.61         | 481            | High clouds, very optically thick           |
| 8       | 4930.43               | 997.65               | 18.53          | 1343           | High clouds, moderate optical depth         |

- cluster visualization for k=9

<img width="1000" height="800" alt="s5p_cloud_properties_visualize_clusters_k=9_3D" src="https://github.com/user-attachments/assets/4419d616-fc67-4838-a0e9-e61a2882a65d" />

- do not use clustering but use cloud properties instead because classes are too coarse 
- 


### Solar Radiative Transfer Input Parameters

| Input parameter              | Values                                                                 | Calculation/Description                                                                                 | Data source                                                                                             |
|-----------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Hour of day** | {15: [9, 10, 11, 12, 13, 14, 15], 46: [8, 9, 10, 11, 12, 13, 14, 15, 16], 74: [6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17], 105: [5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18], 135: [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20], 166: [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21], 196: [3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20], 227: [4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19], 258: [6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18], 288: [7, 8, 9, 10, 11, 12, 13, 14, 15, 16], 319: [8, 9, 10, 11, 12, 13, 14, 15], 349: [9, 10, 11, 12, 13, 14]} | Used to calculate the solar zenith angle in libRadtran. Get sunrise and sunset for Bergen location from astral python package, convert to UTC and space the sunshine linearly with one entry per hour. | https://www.gaisma.com/en/location/bergen.html  |
| **Day of year** | [15, 46, 74, 105, 135, 166, 196, 227, 258, 288, 319, 349] | 15th of each month of the year | | 
|**Latitude/Longitude** |  N 60.39, E 5.33 | Latitude and longitude of Bergen city center, also used in GEE code | |
| **Surface albedo**           | [0.081, 0.129, 0.174, 0.224, 0.354]                                     | Percentiles 5, 25, 50, 75, 95 from S5P albedo data                                                       | Sentinel-5P empirical values                                                                             |
| **Altitude (km)**            | 0.08                                                   | 50%, 75%, 95% percentiles from DEM at 30m resolution in Bergen: [0.08, 0.226, 0.521]. Only compute for 50% percentile because the differences in data are not that big and runtime improvements are large                                | Copernicus DEM                                                                                           |
| **Effective droplet radius** | WC: 10 μm<br>IC: 50 μm                                                 | Water clouds from libRadtran example and from Han (1994); ice clouds from Hong & Liu (2015): typical effective radius for ice cluods in Bergen latitude                               | libRadtran, Han (1994), Hong & Liu (2015)                                                                            |
| **Liquid/Ice water content** | LWC: 0.1 g/m³<br>IWC: 0.015 g/m³                                       | LWC from libRadtran example and Lee et al. (2010); IWC from Hong & Liu (2015) and libRadtran                                           | libRadtran, Lee et al. (2010), Hong & Liu (2015)                                                                            |
| **Cloud optical depth (COD) at 760 nm** | [1.0, 3.41, 5.50, 7.68, 10.18, 13.67, 19.34, 27.79, 42.03, 73.23, 125.42, 250.0] | Percentiles 1, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99 from Sentinel-5P                                                                         | Sentinel-5P COD statistics                                                                               |
| **Cloud base height (km)**   | [0.167, 0.285, 0.571, 0.915, 1.286, 1.753, 2.370, 3.171, 4.165, 5.451, 6.543, 8.498] | Percentiles 5, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99 from Sentinel-5P                                                                         | Sentinel-5P cloud base height                                                                            |
| **Cloud thickness (km)**     | 1.0                                                                    | Fixed for majority of clouds based on S5P                                                                 | Sentinel-5P                                                                                              |
| **Atmospheric profiles**     | ['midlatitude_winter', 'midlatitude_summer']                               | Use midlatitude_summer for Apr–Sep, midlatitude_winter otherwise, suggested for latitudes of around 45, summer profile measured on 15th July, winter profile measured on 15th Jan in latitude 45 | libRadtran standard atmospheres                                                                          |
| **Cloud phase**              | ['ice', 'water']                                                       | Used to set effective radius and IWC/LWC                                                                 | libRadtran input                                                                                         |
| **COD scaling factor**       | 1.0                                                                    | Tau is nearly wavelength-independent (~2% variation); use tau₇₆₀ ≈ tau₅₅₀                                | Serrano et al. (2015)                                                                                    |
| **Aerosol optical depth (AOD)** | {1: 0.077, 2:0.081, 3:0.075, 4:0.087, 5: 0.110, 6:0.103, 7:0.104, 8:0.109, 9: 0.094, 10:0.061, 11:0.067, 12:0.072}                                                                | Monthly average AOD (Angström coefficients not available from Modis for the selected dates and region)                                                       | Nikitidou et al. (2014), MODIS                                                                         |


### Effect of albedo on GHI 
<img width="1200" height="600" alt="GHI_diff_vs_hour_albedo" src="https://github.com/user-attachments/assets/d50844a6-8fab-48e6-9e0e-aaada16bb793" />

- albedo has effects of +- 75 W/m² on GHI, the effect is more pronounced on cloudy days

### Effect of altitude on GHI 
<img width="1200" height="600" alt="GHI_diff_vs_hour_altitude" src="https://github.com/user-attachments/assets/b4b251ee-e313-4daa-9543-9021ff1d5d52" />

- altitude has effect +- 12, effect is more pronounced on clear days 

--> since there are more cloudy days than clear days and the magnitude of the effect is larger, remove variability for altitude and just model for altitude = 0.08 (median)

### AOD from MODIS 550nm 
- monthly averaged Aerosol optical depth values from modis (2016-2024 in Bergen)
<img width="1000" height="500" alt="aod_550nm_monthly" src="https://github.com/user-attachments/assets/e2863a38-63f3-48bd-9b9c-c841b8164c85" />


- quite high variability within months. Select mean value as representative.


### Effect of AOD on GHI 
These plots were generated for doy = 105


|DOY = 105 | DOY = 166| 
|-------|-----------|
|<img width="500" height="300" alt="GHI_vs_AOD" src="https://github.com/user-attachments/assets/e833d84d-7137-4c50-b94f-1fd6f8428aa2" /> | <img width="500" height="300" alt="GHI_vs_AOD_doy166" src="https://github.com/user-attachments/assets/6e71deca-120c-4e2f-a22f-1ba573beb9c5" />|
|<img width="500" height="300" alt="GHI_vs_AOD_diff" src="https://github.com/user-attachments/assets/9b7d6020-b231-4ff2-b0d7-9d8bb3630abe" /> | <img width="500" height="300" alt="GHI_vs_AOD_diff_doy166" src="https://github.com/user-attachments/assets/e516177a-4c28-4e6f-a919-fb49c0496536" />|



- differences have magnitude of up to -15 W/m² when including custom Aerosol profiles instead of no aerosol profiles. The default aerosol profile overestimates the attenuation through aerosols.  

### Target model 
- Inputs: DEM, satellite images with cloud mask, satellite images with cloud properties (or monthly averages) 
- Output: solar energy map
- Dependencies: libRadtran, python

## Challenges/Questions

## Next Steps
- [x] correctly install uvspec, get minimum working example to work. Read [this page](https://www.libradtran.org/doku.php?id=basic_usage), then perform installation again, check for correct GNU make and Fortran compiler installation. Check README and INSTALL files for more information
- [x] create simple working example with cloud files for different cloud heights, use one layer and take standard values for effective radius (different types for cirrus and opaque) and for LWC (liquid water content). Then re-scale these values using the wc_modify parameter set tau to the satellite-obtained value for cloud optical depth.
- [x] get good parameters for clear sky model: histogramm of albedo values, altidues from DEM, COD, cloud height and thickness for opaque and cirrus clouds, perhaps cloud clustering (cod, cloud height and thickness, generate x classes and take class center as value instead of 3*3*7=63 values with lots of parameter-combinations which don't make sense)
- [x] get from literature average values for LWC and effective radius of droplet size for water clouds
- [x] get atmospheric profile
- [x] is day of year necessary as input to libradtran? If so, provide 15th of each month
- [x] from Modis get monthly averaged AOD at 550nm and monthly averaged Angström coefficients, input this to the model (82*6 ~ 500h ~ 20 Tage Laufzeit)
- [ ] generate cloudy LUT (~14 h runtime)
- [ ] calculate CAFs for ground measurements and validate against satellite-based CAFs (correlation)
- [ ] get DEM from Hoydedata: DSM/DTM, which resolution? 
- [ ] combine DEM and LUT to get surface solar irradiance

# Meeting Notes
- wavelength influences optical depth variability more if the droplets are small and low level clouds, e.g. fog. Usually, droplet size is much larger than wavelength so it matters less. It's okay to take 760nm measured cloud optical depth for 550nm input parameter. 
- Book by Ronald Stull: [Practical Meteorology: An Algebra-based Survey of Atmospheric Science](https://www.eoas.ubc.ca/books/Practical_Meteorology/). Read chapter on clouds and refer to it for effective droplet size radius aso. 
- Get results first, then think about modelling. 
- Ehnberg and Bollen (2005) Interesting and well-recognized approach about how the largest impact on surface solar irradiance is from cloud cover (in oktas). Devise Markov model to simulate cloud patterns. I could use this approach to downscale from daily images to diurnal cloud patterns. E.g. derive transitions matrix for Markov model from weather stations in Bergen to reconstruct diurnal cycle. This will also have implications for practitioners as many high-resolution models struggle with the temporal availability of the data: how to go from one picture per day to full simulation of diurnal cycle?
- From [kartverket](https://hoydedata.no/LaserInnsyn2/) get Hoydedata DSM/DTM models. Download coarse resolution first, then finer resolution. 
