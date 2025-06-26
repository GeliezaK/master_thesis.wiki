## Progress Update
- Distribution of cloud cover values (whole region percentage of cloudy pixels) 
![total_cloud_cover_s2_histogram](https://github.com/user-attachments/assets/2b5ff3fe-7ed1-4ac4-93ea-34bea4faaf99)

### Skytype classification
- classification into sky types according to cloud cover: 


| Sky Type | Cloud Cover | Alltime percentage | Contribution to overall GHI*|
|---------|--------|-----| ------------|
|clear | < 5 % | ~ 10%| ~ 45%|
|mixed | 5 - 89 %| ~ 35%| ~ 35%|
|overcast | >= 90% | ~ 55%| ~ 20%|


- (*) with constant CAF mixed = 0.3, overcast = 0.1, GHI = GHI_clear * CAF

- Sky types per month: 
![sky_types_monthly](https://github.com/user-attachments/assets/64694243-8190-4afa-97e9-56b9a6a9b06f)

- high resolution mean of cloud mask for "mixed" weather type 
- alltime
![cloud_mask_mean_alltime_mixed](https://github.com/user-attachments/assets/b5f9b62c-0796-4762-8cbd-f284828c243f)

- monthly 
![cloud_mask_mean_monthly_mixed](https://github.com/user-attachments/assets/da497caa-d233-481a-8921-17e277c1d560)

- seasonal

![cloud_mask_mean_seasonal_mixed](https://github.com/user-attachments/assets/c053b75e-e269-4900-b206-7ac716964d70)

- simulation results with statistics (30 runs) : 
![simulation_statistics](https://github.com/user-attachments/assets/a9463d1b-3fab-4a59-a397-7b15b04ae9c7)


### CAF for overcast sky type

- CAF calculation based on months for overcast days : there are some CAF values >= 1. This seems implausible given that only overcast days are analyzed. Possible explanations: the Flesland location is actually not cloudy, but sunny, which is possible if some images have e.g. 90% cloud coverage and Flesland is not cloudy. Reflecting surfaces, low solar angle, measurement errors, Sentinel detects thin cirrus as cloud which does not attenuate much GHI. Ideas to fix this: first, ignore CAF values of >= 1. Maybe compute again with different thresholds, e.g. 95% cloud cover or 100% cloud cover. Use other cloud data from other datasets to detect if cloud is cirrus or very high e.g. 
- with outliers :
![caf_by_month_boxplots](https://github.com/user-attachments/assets/66524262-0100-4253-a499-7371c4b03acd)

- without outliers :


![caf_by_month_boxplots](https://github.com/user-attachments/assets/597feaea-0ac2-4c57-b991-13895ee9553b)


- Comparison CAFs with vs without outliers 


| Metric                   | Without Outliers 90% | With Outliers 90% | Without Outliers 99% |
|--------------------------|------------------|----------------| -----------------------|
| Mean of Monthly Means    | 0.337            | 0.372          |0.303 |
| Std of Monthly Means     | 0.057            | 0.069          |0.062|
| Mean of Monthly STDs     | 0.202            | 0.259          |0.191|
| Std of Monthly STDs      | 0.037            | 0.063          |0.045|

- lower mean, less variability within months (smaller std) and accross months, smaller variability of STDs
- CAF parameters with 99% cloud cover as overcast sky threshold


| Month | Mean CAF | Std  | Count obs |
|-------|----------|------|-----------|
| 1     | 0.31     | 0.26 | 17        |
| 2     | 0.27     | 0.24 | 22        |
| 3     | 0.26     | 0.16 | 25        |
| 4     | 0.30     | 0.20 | 21        |
| 5     | 0.39     | 0.17 | 12        |
| 6     | 0.42     | 0.26 | 23        |
| 7     | 0.37     | 0.21 | 32        |
| 8     | 0.23     | 0.17 | 24        |
| 9     | 0.29     | 0.18 | 34        |
| 10    | 0.30     | 0.17 | 24        |
| 11    | 0.27     | 0.16 | 24        |
| 12    | 0.22     | 0.10 | 10        |

-----
### Similar studies 
- One study in Greece used geostationary satellite data to model surface solar irradiance based on cloudiness and other atmospheric parameters. They performed k-means clustering to find optimal number and location of measuring stations for solar irradiance observation/forecasting. They didn't use it to calculate the potential of solar energy however and resolution is much worse than in my study (0.05° ~ 5x5 km). 
- One study used satellite data (geostationary GEOS) to estimate solar irradiance at surface level and compared satellite estimates with ground measurements and found good agreement. Again, 3km resolution and does not take into account the rooftop area. 
- another study used empirically estimated CAF parameters (with randomness) for each okta and a Markov model with okta probability transitions matrix to simulate solar irradiance solely based on cloud cover - location independent, with no seasonal effects and no satellite imagery 
- difference to other models that estimate surface solar irradiance based on cloud cover: there are data of albedo, cloud height aso from the same instrument (with Sentinel-2 I only have binary cloud information, but much higher resolution than geostationary satellites). 
- One study in Greece does the same with cloud properties from EUMETSAT, they don't take cloud shadow into account but instead calculate CAF values for each pixel and estimate the surface solar irradiance and the PV potential from these data. On a smaller scale and using rooftop data, the higher resolution will be important, as well as shade from neighboring mountains. 
- Novelty of this project: smaller scale (25x25 km region with 10m resolution) vs. country-wide, combination with rooftop PV estimation (OSM data) vs. solar irradiance/power on a broad scale only, clustering of neighboring regions to identify solar irradiance profiles - this study is tailored to Bergen's unique topography for district-level planning
- Sentinel-2 data: opaque and cirrus clouds 60m resolution, Modis data: albedo, monthly optical thickness, ... --> Create lookup-table of CAF values using libRadtran -> calculate the shadowy pixels using SZA, cloud height, cloud type. Get monthly/annual estimates of solar irradiance. Compare estimated values with measured Florida and Flesland values. If there is a good fit, model solar energy from the solar irradiance for the past 9 years. Derive annual, monthly aso. Cluster the solar irradiance/solar energy map for neighborhoods with different seasonal patterns. 
- 

## Challenges/Questions
- how to model solar surface irradiance exactly: Other models use geostationary satellites (lower resolution, but more information on albedo, cloud optical thickness etc). I could combine my measurements with other satellites, but there will be different revisit intervals so I will not have the exact same values as for the cloud mask. I can get some cloud properties from other satellites and generate a CAF lookup table using libRadtran. Then, I can estimate the surface solar irradiance using these CAF values. 
- Mapping the cloudy pixels to surface shadowy pixels seems irrelevant because I ignore cloud motion. I assume that clouds stay in place the whole day anyways. This is a physically non-sensical assumption, so calculating shadows does not seem to make sense. Also, observation times are 13-15 local time, so the sun is relatively high in the sky anyways?


## Next Steps
- [ ] estimate mixed day contribution according to high-resolution images 
- [ ] research similar studies to this project: summarize papers in overleaf table/document
- [ ] instead of measuring CAF myself, use values from other studies? 

# Meeting Notes 