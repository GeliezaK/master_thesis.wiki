## Progress Update
### Aggregated analyses
- use 25x25km as size of ROI to cover Flesland weather station at Bergen airport 
- analyzed Florida and Flesland ground measurements for daily aggregated data 

| Snow cover Florida | Cloud Cover Flesland + Florida |
| -------------------|-------------|
|![monthly_snow_cover_Florida](https://github.com/user-attachments/assets/37187d65-4493-4963-90c3-21a1dec6ec89)|![mean_middle_cloud_cover_Florida_vs_Flesland](https://github.com/user-attachments/assets/1e1ea61d-526b-41dc-8ece-102faf9544a8)|

- Compare Florida and Flesland cloud cover measurements with satellite data


![mean_middle_cloud_cover_Florida_vs_Flesland_vs_Satellite_pct](https://github.com/user-attachments/assets/a13ecb9a-7655-478b-b279-2a3445c62908)

- missing values from ground measurements in variable "mean_cloud_cover"
 ![seklima_mean_cloud_cover_data_coverage_doy](https://github.com/user-attachments/assets/d0d9d56e-87eb-4e61-b8c3-72d4e3ea8872) 

 ![seklima_mean_cloud_cover_NA](https://github.com/user-attachments/assets/99a5fc69-37e9-43c5-9cd5-09ef6a5d5b76)

- around 50% missing data per monthly aggregates
- more missing data in Florida than in Flesland
- missing data roughly equally distributed, so analyses per doy and per monthly aggregate should be possible

- Cloud cover S2 vs Flesland & Florida : 

![yearly_monthly_cloud_cover_s2_vs_florida_flesland](https://github.com/user-attachments/assets/d817ca62-5952-48d8-98e1-d88a3f5a4f6d)

![yearly_monthly_cloud_cover_s2_vs_florida_flesland](https://github.com/user-attachments/assets/02a72f46-b296-48e3-9cc1-b6d15323fda2)

- Caveats: daily aggregated data vs hourly (are hourly data available?) observations at 6 12 and 18 UTC  
- Observations capture only small range of roi  
- New analyses with better temporal resolution: PT3H data from Florida and PT1H data from Flesland (until 2020-05-05) and from 2020-05-05 PT10M data from Flesland
![yearly_monthly_cloud_cover_s2_vs_florida_flesland_PT10M-PT1H](https://github.com/user-attachments/assets/fffba486-f4ff-4a7b-8406-0dba9c81c860)

- with uncertainty 
![yearly_monthly_cloud_cover_s2_vs_florida_flesland_with_uncertainty](https://github.com/user-attachments/assets/199b6dc8-1352-4953-a07d-def3631e9f9d)


- with number of observations
![yearly_monthly_cloud_cover_s2_vs_florida_flesland_with_nobs](https://github.com/user-attachments/assets/6b7b975a-320e-44ad-92a7-0e05561b6f36)

- new monthly aggregated analyses for hourly/minute data: 
![mean_middle_cloud_cover_Florida_vs_Flesland_vs_Satellite_pct_PT10M-PT1H](https://github.com/user-attachments/assets/a779c6a7-a008-44b4-bc30-33931b752f40)

- with uncertainty 

![mean_with_std_cloud_cover_Florida_vs_Flesland_vs_Satellite_pct_PT10M-PT1H](https://github.com/user-attachments/assets/15a416c0-854d-4d31-8432-aca384b80a91)


- time differences between paired florida, flesland and s2 measurements
![time_difference_between_s2_florida_flesland](https://github.com/user-attachments/assets/b951b716-455f-4e88-adfa-8b75bae5f9af)

- correlations and accuracy measures s2 vs ground measurements. Heavily skewed distribution, ground measurements don't provide as much distinction in cloud cover due to measurements in oktas. 


![correlation_hist_2D_s2_florida_flesland_cloud_cover](https://github.com/user-attachments/assets/b0662b60-9872-4dee-9e8b-e4ca00c0a3e0)

### High resolution analyses

### Monthly aggregates
- per pixel mean of cloud mask (binary cloud 'yes' or 'no) ~ "Frequency (%)" of clouds in this pixel
![cloud_mask_mean_months_landmarks](https://github.com/user-attachments/assets/10019cdf-14fa-42cb-9bad-2652508d656d)
  
- pixel count histograms : 
![cloud_mask_histograms_months](https://github.com/user-attachments/assets/266f9262-292f-42c6-b5e9-d51ee2d1d4e6)


#### All time aggregates
- all time mean high res: Compare Q1, Median and Q3 quartile: extremely skewed distribution, more than 50% of the time there is a complete cloud cover

![cloud_prob_percentiles_landmarks](https://github.com/user-attachments/assets/8f6805e4-6434-4e61-b795-2dc9bf69651e)


#### Seasonal means


| Cloud frequency | Pixel values |
|-------------------|--------------|
|![cloud_mask_mean_seasons_landmarks](https://github.com/user-attachments/assets/0d268226-6d48-4980-be65-a811554631d6)|   ![cloud_mask_histograms_seasons](https://github.com/user-attachments/assets/ec2bdc24-3f10-458e-a8c3-bb26651a10ac)|

#### yearly means 

| Cloud frequency | Pixel values |
|-------------------|--------------|
|![cloud_mask_mean_years_landmarks](https://github.com/user-attachments/assets/7aaebdf0-174d-476f-9a6c-1a48bbea65f0)|![cloud_mask_histograms_years](https://github.com/user-attachments/assets/292ece33-6ed3-4257-8a9c-b3ecd4804218)|

#### Spread
- monthly 

![cloud_prob_monthly_percentiles_landmarks](https://github.com/user-attachments/assets/b832bf97-f2f1-475d-b650-6eff2a6af874)
 
- seasonal 
![cloud_prob_seasonal_percentiles_landmarks](https://github.com/user-attachments/assets/42f9939a-84da-4911-b10d-ee64db82f399)

------
### Clustering Analyses

- Kmeans Clustering results 


| params | cluster description | image |
|--------|---------------------|-------|
|K-Means, n=3, scale = 10, numPixels=40000| yellow = water (low cloud throughout), red = land 1 with high cloud in summer, low cloud in autumn (and winter), green = land 2 with high cloud in autumn (and winter), low cloud in summer (q1) |![kmeans_clusters_k3](https://github.com/user-attachments/assets/81124a51-66b2-46a1-8a61-687f551cf462)|
|K-Means, n=4, scale = 10, numPixels=40000| yellow = water, red = land, high cloud summer, low cloud autumn, green = land low cloud summer, high cloud autumn, blue = land, low cloud throughout |![kmeans_clusters_k4](https://github.com/user-attachments/assets/091d5f2b-514c-45cf-a870-eb7b17ac0b90)|

- Elbow method, silhouette score 

![elbow_method_silhouette_score](https://github.com/user-attachments/assets/0ff0d7e5-dc1b-4649-8691-6d5b24cc3dfb)

- top ten discriminative features 


| Top 10 features k3 (std of mean) | Top 10 features k4 (std of mean) | 
| -------------------|--------------------|
|   q1_nov       19.133578 <br> q1_aug        18.213214 <br> q1_jul        17.158352 <br> q1_summer     15.896279 <br> q1_autumn     15.063576 <br> q1_alltime    13.424490 <br> q1_sep        13.374884 <br> q1_feb        13.198154 <br> q1_oct        12.791961 <br> q1_dec        11.167685  |     q1_aug        21.512855 <br> q1_jul        19.493129 <br> q1_summer     18.511489 <br> q1_nov        17.796754 <br> q1_autumn     14.786309 <br> q1_sep        14.601805 <br> q1_alltime    13.416573 <br> q1_oct        12.681661 <br> q1_feb        12.054789 <br> q1_mar        10.345168     |

- top 5 discriminative features with boxplots 
![boxplot_top5_features_k3_k4](https://github.com/user-attachments/assets/8f81ab6d-d698-46d1-ad01-53b3cab9f9e4)

- season features and alltime with boxplots per cluster 

![boxplot_season_alltime_features_k3_k4](https://github.com/user-attachments/assets/9378a0d9-160f-4867-b775-e0cc3a8eaf27)


------ 
### Geostationary satellites 
- EUMETSAT CM SAF data access (only able to download large files): https://wui.cmsaf.eu/safira/action/viewHome 
- [CLAAS-3](https://data.europa.eu/data/datasets/eo-eum-dat-0820?locale=en) dataset available at CM SAF 
- Tool to extract METEOSAT data by region (does not include Bergen): https://nsrdb.nrel.gov/data-viewer 
- [Wekeo](https://wekeo.copernicus.eu/) Copernicus access to CLAAS-3 data? 

### Solar Irradiance Model
- combine cloud mask from Sentinel-2 with data about cloud height/cloud optical thickness/cloud type (cirrus/opaque) from different datasets 

| Dataset | Parameters | Spatial resolution | Temporal resolution | Overpass time |
| --------|------------|----------------|------------------|---------------|
|[Sentinel-5P Offl Cloud](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S5P_OFFL_L3_CLOUD#bands)| cloud_top_pressure, cloud_top_height, cloud_base_pressure, cloud_base_height, cloud_optical_depth | 1132 m | 2 days |   13:00 and 14:00 local time (CET/CEST) most days (TODO: confirm this!)|
| [Sentinel-2 Harmonized](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_HARMONIZED) | binary opaque_cloud binary cirrus_cloud | 60 m | 5 days | S2-overpass time (13-15:00 local time)|
| MOD09GA | snow mask, cirrus mask, cloud shadow | 1km | daily | ? | 
|[GOES-16 MCMIPC Series](https://developers.google.com/earth-engine/datasets/catalog/NOAA_GOES_16_MCMIPC#description) | several bands that could be combined to get values such as cloud height, cloud optical thickness etc? | 2 km | 10 min | ? |
|[Landsat 8/9](https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_TOA#bands) | cloud dilation, cirrus cloud, cloud shadow, snow | 30 m | 16 days | similar to S2| 

## Challenges/Questions
- how to include uncertainty in monthly aggregated plots? 
- what is the value of adding high resolution cloud cover to PV potential estimation? Why is there an assumption that this will make a difference? It looks like there are some effects of local cloud climate, but they might average out and not result in different PV potential in different neighborhoods at all. The effects are small (20% local differences at best) and only present in some months, particularly winter months, when there is little sunlight and PV potential anyways. The changes in cloudiness are present where there are big changes in elevation. However, most houses are present in low-lying areas anyways. I expect that there will not be any effect of locality, and that the high resolution does not yield any insights on top of, say, a general cloudiness factor. I could compare several models (average cloud factor vs. high resolution cloud map vs. seasonal cloud factor), but still I wonder if the high-resolution approach is justified?
- data are heavily skewed - median pixel value is the same (100) accross seasons and the whole time range. High cloudiness in Bergen overall. Does it make sense to use mean as overview statistic?
- How to deal with border pixels: how to determine the cloud shadow here if the sun is at a low angle? Increase radius of cloud data? 


## Next Steps
- plot OSM building data on high-res plots to show where the population is
### Workflow for solar irradiance modelling
##### June 4
- [ ] 1. choose a model to compute clear-sky GHI (e.g. PVlib Ineichen-Perez, ...). Calculate clear-sky GHI over course of year and plot. Make monthly aggregates, perhaps.
##### June 10 
- [ ] 2. Get GHI ground measurements and pair with s2 acquisition times. High temporal resolution is desirable, is +-1 minute enough? 
- [ ] 3. Map cloud shadow onto pixels using solar angle, fixed cloud height. 
##### June 13
- [ ] 4. Make dataframe with variables is_shadow_Florida, is_shadow_Flesland (identify if Florida or Flesland pixel has cloud shadow), neighborhood_cloud_cover_florida and flesland (determine if the neighborhood is in shadow or not, and total cloud cover. 
- [ ] 5. Determine CAF as CAF = f(is_shadow, neighborhood_shadow, month). 
- [ ] 6. Calculate GHI using this CAF * GHI_clear depending on fixed cloud height, solar angle aso. 
- [ ] 7. Compare calculated values with GHI ground measurements/Other simulated GHI data. How accurate is this approach? How much variance is explained with this CAF approximation?
##### June 27
- [ ] 8. Refine CAF estimation: a) get cloud height from different dataset. Aggregate for each month to see if there are seasonal effects. b) get cloud type or cloud thickness from different dataset. Aggregate for each month to see if there are seasonal effects. 
- [ ] 9. Check if more variance is explained using this new CAF
##### July 9
- [ ] 10. Refine CAF estimation: get geostationary satellite data for hourly/... cloudiness values. Determine CAF as CAF = f(is_shadow, neighborhood_shadow, month, time_of_day). 
- [ ] 11. Check if more variance is explained using this refined CAF. 
##### July 18
- [ ] 12. Choose best model for CAF. Compute GHI as GHI = GHI_clear * CAF(is_shadow, neighborhood_shadow, month, time_of_day). Plot predicted (mean, std, Q1, ...) GHI for whole area over different time intervals (months, seasons, time of day)
- [ ] 13. Compute GHI with one cloudiness factor for Bergen (alltime aggregate). 
- [ ] 14. Compute GHI with one cloudiness factor per season. 
- [ ] 15. Compare GHI models with one another and check if there is any additional explained variance through high-resolution model. 
##### August 1
- [ ] Add OSM building data to calculate overall PV generation 
##### August 9
- Start writing methods 


### Research topics
- research: solar irradiance modelling; influence of cloud optical thickness, cloud height, cloud type, solar zentith angle on surface solar irradiance. 
- research: geostationary satellites for daily analyses, how to get which datasets
- research: which datasets to use to combine several cloud factors with S2 high res dataset: look into GEOS and Sentinel-5P and confirm overpass times 

### optional: 
- subset correlations analyses by cloudy, overcast, sunny days (data from seklima.no), by cloud type, cloud height or by snow and see if corerlations are affected. Plot correlation coefficients for different groups. Optionally perform Fisher's r to z transformation to test for significant difference between correlations


# Meeting Notes
- periods with calm, clear or mixed sky weather contribute disproportionally to the energy production, so it does make sense to look at spatial patterns for those days. 
- Most differences between water and land because water is cooler, so clouds move along the shoreline
- divide the data into overcast and clear/mixed-sky days 
- treat overcast days more simply than clear-sky days: simply multiply by some cloud attenuation factor, ignore spatial resolution because there will be no local differences
- analyze spatial patterns for clear-sky days only. 
- first draft of model: assume the same cloud cover over the whole day, analyze spatial patterns, maybe perform PCA or clustering analysis to find different regions 
- ignore shadows at borders, make simple assumptions at first
- Analyze the effect of clear sky on the overall solar energy production vs. overcast days 
- 