## Progress Update 
- reasons to use Landsat 4-9 data : 1. more historical data, 2. approximately the same temporal resolution as Sentinel-2 if multiple satellites combined, 3. higher quality of cloud flags because thermal bands are used, making it possible to use this data for cloud detection without verification from ground measurements. 4. more information on type of cloud (cirrus or normal cloud or cloud shadow), 4. more information in dataset such as time of observation, altitude, sun azimuth, sun elevation, quality of observation etc. 
- reasons to use Sentinel-2 data: 1. more observations (8000 vs. 4000 from all landsat satellites), 2.  only cloud probability is needed, cirrus cloud can be omitted. 3. Can verify if pixels are snow using ground measurements from Florida, 4. higher spatial resolution! 5. Higher temporal resolution
- Landsat Collection 2 Level 2 data excludes all data with <76° solar zenith angle, that excludes all winter and large parts of the spring and autumn months. Use Level 1 data instead with Landsat's simple cloud algorithm. 
- landsat and sentinel both pass the Bergen area around 13:00 - 15 local time (summer vs. winter time) --> diurnal analyses do not make sense. 
- elevation of cirrus clouds is 7000 - 9500 m above sea level [(Wikipedia)](https://en.wikipedia.org/wiki/Cirrus_cloud)
----------
- Plot data availability for sentinel across different time ranges. Missing data in December and January and in some years. 


![doy_monthly_seasonal_yearly_coverage](https://github.com/user-attachments/assets/8362c8c7-da13-4cb9-9216-fdc2d90ca62e)


![data_coverage_yearly_monthly_combined](https://github.com/user-attachments/assets/aadbd119-6ff9-4188-92f0-abd35dfe581a)


| Time of acquisition Sentinel | Time of acquisition Landsat |
| --------------------| -----------|
|![acquisition_time_sentinel](https://github.com/user-attachments/assets/4b2c2388-9447-470f-9f23-f75c2ced30a9) |![acquisition_time_landsat](https://github.com/user-attachments/assets/b16f817f-7b55-4c23-a456-91ddd242f034)|

- missing data in December and January is due to [poor illumination in high latitudes](https://gis.stackexchange.com/questions/419434/why-are-there-no-sentinel-2-images-in-northern-latitudes-from-november-to-januar#:~:text=Image%3A%20enter%20image%20description%20here) around that time. Sentinel-2 follows a sun-synchronous orbit to ensure the same local visit time. Around the winter months, there simply isn't enough light present to get high quality reflections. The “local constant viewing condition” requirement (similar sun angle in all scenes) breaks down when the sun moves rapidly each day, so nearby orbit tracks would have very different illumination​. According to [dataset documentation](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_CLOUD_PROBABILITY#:~:text=probability%20estimates%20for%20Sentinel,offers%20cloud%20probability) "Areas missing any or all of the bands are masked out" - so probably there is just no Sentinel-2 image present to compute the cloud cover on. 
- [weather in Bergen](https://weatherspark.com/s/52849/3/Average-Winter-Weather-in-Bergen-Norway)
- instabilities in data coverage before March 2017: [Sentinel-2B started in March 2017](https://www.esa.int/Enabling_Support/Operations/Sentinel-2_operations#:~:text=Sentinel,2B), Sentinel-2A was launched in June 2015. During ramp-up phase, there were intensive test acquisitions, so maybe that's why there are more images in August 2015 ? There may be multiple images per day in high-latitude areas (e.g. Bergen) due to overlapping swaths.
- more data in march/April 2025 due to [exceptional temporary extension campaign of Sentinel-2A](https://dataspace.copernicus.eu/news/2025-1-27-sentinel-2a-exceptional-temporary-extension-campaign-starting-march-2025?utm_source=chatgpt.com). In early 2025, the European Space Agency (ESA) and the European Commission initiated a one-year extension campaign for Sentinel-2A, starting in March 2025. This decision was made to enhance data availability and meet the growing demands of the user community. As part of this campaign, Sentinel-2A was maneuvered into a new orbital position, 36 degrees apart from Sentinel-2B, allowing for increased observation frequency. This configuration enabled Sentinel-2A to provide additional observations occurring two days apart from Sentinel-2B and one day apart from Sentinel-2C, effectively increasing the revisit frequency over Europe, including Norway.
- Sentinel-2B not fully operational until [June 2017](https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-2/First_Sentinel-2B_images_delivered_by_laser#:~:text=Following%20its%20launch%20on%207,Union%E2%80%99s%20Copernicus%20environmental%20monitoring%20programme)
- Sentinel-2A comissioned in [October 2015](https://en.wikipedia.org/wiki/Sentinel-2A#:~:text=The%20satellite%20captured%20its%20first,7%20%5D%3A%208)

------
- Data exploration and cleaning: Downloaded aggregated data to analyze cloud cover over whole Bergen ROI for different temporal aggregates (daily, monthly, seasonally, yearly). Found that > 30% of data are missing due to Bergen area not actually being covered. Removed this data.
- Found that some invalid data are present where total_pixels < cloudy_pixels. This is due to the different counting of pixels using ee.Reducer.sum (weighted reducer, includes more pixels) and ee.Reducer.count (unweighted reducer, includes less pixels). Refactored code to use weighted Reducers for both cloudy and total pixel count. 
- all other values are within expected range. As expected, high correlation between average cloudiness and cloud cover (r= 0.9965) and no correlation between number of total pixels and overall cloud cover (r = -0.014). 

- Overall cloud cover across the months and years: 
![yearly_monthly_cloud_cover_avg_cloud_prob](https://github.com/user-attachments/assets/0f0aed86-67ba-472e-a047-2c5f411829e3)

- aggregated cloud cover for each month: 

![cloud_cover_monthly_avg](https://github.com/user-attachments/assets/e107918d-8c0b-4b94-ba46-8405374e96ff)


## Challenges/Questions
- Why is coverage in Mar-Nov 2016 (one satellite) as high as in other years, when there were 2 satellites?
- Dataset only contains cloud probability and timestamp as variables. To model solar irradiance, other data such as cloud height need to be estimated as a constant, or depending on time of the year.
- Sentinel-2 images are all recorded between 1pm and 3pm local time, so no diurnal analyses possible. 
- cloud cover data seems improbable. Verify against ground measurements?

## Next Steps
- analyze aggregated data, verify with ground measurements
- if necessary combine MOD09GA data with this dataset
- analyze cloud mask per pixel
- 

# Meeting Notes
- if not enough data in winter, this may well be neglected because there is neglegible amount of sunshine in december ( only a few 100 W/day) 
- if there is more data in 2016, this might be because of the processing algorithm which they might have adjusted later
- Resources from Igor per mail: Landsat cloud mask algorithm example, papers for impact factors on surface solar irradiance, papers about weather/solar irradiance modelling specifically in Bergen 
- focus on seasonal analyses first using Sentinel-2 based data, later add data from geostationary satellites (e.g. Geos, Meteosat,...) to add diurnal analyses (will have higher temporal resolution but worse spatial resolution, around 2-4 pixels in study area) 
- peak in cloud cover in July probably not statistically significant, but the overall patten is recognizable and makes sense: lower cloud cover in April/May, more clouds in autumn and especially winter months
- type of cloud cover differs in Bergen: more stratus in autumn, cumulus in spring
- use seklima.no as main source for weather data in Bergen 
- after aggregated analyses: combine with modis cloud mask data to get a more sophisticated cloud mask and to compare if they align well. Could also be used to detect possible artifacts due to snow. 
- perform high resolution cloud climatology using Sentinel-2 based cloud data, maybe in combination with MODIS data
- make simple model for solar irradiance first, then perhaps make it more complex using other datasets to get cloud height, cloud depth aso. But it is probable that the solar angle has most influence on surface irradiance because the optical depth will be large if the angle is small even through thin clouds. Biggest sensitivity to cloud depth and height is expected if the sun is high in the sky. 
- Igor availability: first and second week of June, first and last week of July, last week of August
- Next meeting 5th June 10 am 