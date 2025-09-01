## Progress Update 
- My understanding of the process for diurnal analyses: 
1. Get cloud fraction/cloudiness data from geostationary satellites or re-analysis tools. Coarse spatial resolution is fine. At least 3hr temporal resolution.
2. For different seasons, look at how the cloudiness pattern changes over the course of a day. Compare land with ocean pixels. Can we observe a switch in patterns around noon time when clouds go from land to sea or vice versa? 
3. Use kriging with external drift to interpolate from coarse to fine cloudiness (use cloudiness in high-res image as external drift)
4. Compute cloudiness factor depending on solar panel orientation: for different orientations for each time-location configuration, calculate the cloudiness factor f(orientation, time_of_day, season)

### GHI Simulation results 
- 2018-2025

<img width="1400" height="600" alt="surface_ghi_mean_scale_10" src="https://github.com/user-attachments/assets/5b89883b-edd1-4506-9dfc-fbf0e918fa29" />


- seasonal 
<img width="1000" height="1000" alt="surface_ghi_seasonal_scale_10" src="https://github.com/user-attachments/assets/3c00be15-817e-4989-b26c-f2a87de6fbf0" />


- monthly 
<img width="1000" height="1000" alt="surface_ghi_monthly_scale_10" src="https://github.com/user-attachments/assets/c77a8b5a-2129-48c5-be7c-19a219a3f6f1" />


### Merging datasets 
-  Max temporal difference should be 15 min. Average wind speed in Bergen is 6.5 m/s throughout the year (https://de.wikipedia.org/wiki/Windgeschwindigkeit).  That means clouds can travel ~ 6 km in 15 minutes, 12 in 30 minutes

### Diurnal analyses datasets

| Product name | Satellite | Temporal res. | Spatial res. | Variables | Area | Notes |
|----------|--------|--------------|------------------|-----------|----------|-------|
|COMET-2 | Meteosat | Hourly, mean | 0.05° ~ 2-5 km | fractional cloud cover | Meteosat disk (Bergen included) | Data size 180GB for one year, no pre-selection of area available, only available until 2020-12-31| 
| CLAAS-3 | Meteosat | 15 min | 0.05° ~ 2-5 km | Cloud cover, cloud optical depth, cloud mask | " | Data size several 400 GB per year, too large for download | 
|MERRA-2 Radiation Diagnostics | GEOS| hourly, mean | 69375 m x 55000 m | Cloud fraction at different altitudes, cloud optical depth, etc. | Global | Available via GEE | 
| NOAA/NCEP_DOE_RE2 | GEOS | 6 hours | 120 km | Cloud fraction per pixel | Global | Available via GEE | 

### Diurnal analysis workflow
1. Download COMET-2 hourly mean cloud fraction/CLAAS-3 15-min cloud mask + cloud property data at 0.05° resolution (5x3km) for 1-3 years (large datafiles). ~~Import to Earth Engine.~~ (2 days)
---> CLAAS-3 Download size is 229MB * 12 * 2, so 1-2 hours download time + 1 hour processing time for cropping to Bergen roi (for 2 years of data)
2. Create a table that stores values for function f(x,y,h,m), which gives the cloud fraction for each pixel (x,y), hour of day h and month m. (1 day)
3. Analyze the effect of distance to coast and time of day on cloud distribution (Is there a switch of peak cloud coverage from water to 
land?) (1 day)
4. Downscale the cloud images to higher spatial resolution using Area-to-point Kriging with one or more external covariates (monthly aggregated
cloud probability at 10m, from noon-time Sentinel-2 images, and, distance to coast at 10 m resolution) (~~5~~ 10 days) Problems: kriging is slow, instead use regression first, then kriging using nearest neighbor window on residuals only?
~~5. Calculate in 3D model where sunbeam travels through clouds in downscaled images: find for each pixel x,y the solar zenith and azimuth angles depending on time, then find the neighboring pixels and their cloud property information (cloud optical thickness, cloud height, cloud phase, cloud mask). (5 days)~~
6. From the existing look up table (LUT) for GHI values created from libRadtran, retrieve the DNI and DHI at surface level for each pixel in the 
downscaled images. ~~Transpose DNI, DHI to total irradiance in plane of array POA(b, g, h) where b is the tilt, g is the azimuth and h is hour of day, using standard models (Perez or Hay-Davies).~~ (3 days) 
7. Use Digital Surface Model (DSM) to calculate shade for each hour and month. Set DNI to 0 if in shade. (1 day)
~~8. For each pixel, generate the function of solar irradiance f(b, g, h, m) where b is tilt, g is azimuth, 
h is time of day (hour) and m is the month. (2 days)~~
9. Simulate for the whole year, e.g. calculate exact GHI for a certain number of days of year and hours and interpolate the gaps. (5 days)
10. Validate model outputs against ground measurements in Florida and Flesland. (5 days)
11. Compare to model with just one climatological cloud factor, especially monthly solar energy productions. (5 days)

total 33 work days

What this project contributes to existing research: 
1. Multi scale data fusion: Combination of high-spatial low-temporal resolution satellite images with low-spatial high-temporal resolution satellite images. This 
helps increase the accuracy of estimating solar energy potential. Other studies work either at a higher spatial resolution (1km+) and at national scale
(e.g. Yang et al. 2022, Zagouras et al. 2013, Nikitidou et al. 2015, Zhang et al. 2022) or 
don't take detailed cloud information into account (e.g. Rees et al. 2025)
2. City-scale solar resource mapping: Generation of a fine-scale (10 m) cloud-informed solar irradiance climatology for Bergen, validated against ground measurements.
3. Rooftop-relevant POA irradiance modeling: Extension from GHI to plane-of-array irradiance, can be used in further analyses to identify optimal tilt and orientation of PV plants.

### Diurnal analyses cloud land/ocean

<img width="937" height="263" alt="hour_max_cloud_cover_month_7" src="https://github.com/user-attachments/assets/da4ced1d-7c82-4633-89e1-8c9005a5f224" />


#### Order checklist CM SAF

| Dataset | Time Range (< 1TB) | Status | 
|----------|-------------------|----------|
|CMA | 2018-08-01 - 2020-08-01 | Downloaded |
|CMA | 2020-08-02 - 2022-07-31 | Ordered | 
|CPP | 2018-08-01 - 2018-12-31 | TBD | 
|CPP | 2019-01-01 - 2019-05-31 | TBD |
|CPP | 2019-06-01 - 2019-10-31 | TBD |
|CPP | 2019-11-01 - 2020-03-31 | TBD |
|CPP | 2020-04-01 - 2020-09-31 | TBD |
|CPP | 2020-10-01 - 2021-02-28 | TBD |
|CPP | 2021-03-01 - 2021-08-31 | TBD |
|CPP | 2021-09-01 - 2022-01-31 | TBD |
|CPP | 2022-02-01 - 2022-07-31 | TBD | 
|CTX | 2018-08-01 - 2019-01-31 | TBD | 
|CTX| 2019-02-01 - 2019-07-31 | TBD |
|CTX| 2019-08-01 - 2020-01-31 | TBD |
|CTX| 2020-02-01 - 2020-07-31 | TBD |
|CTX| 2020-08-01 - 2021-01-31 | TBD |
|CTX| 2021-02-01 - 2021-07-31 | TBD |
|CTX| 2021-08-01 - 2022-01-31 | TBD |
|CTX| 2022-02-01 - 2022-07-31 | TBD |

### Project outline without diurnal analyses 
- Following steps and analyses to build on the modelled surface solar irradiance: 
0. Map the clouds to cloud shadow pixels. 
1. Add OSM data : calculate how much solar energy may be produced 
2. Analyze variance: How much variance is attributed to cloud position, solar angle, terrain shading? --> How important is it to take spatial variability of clouds into account? 
3. Comparison to model with one climatological cloud factor. 
4. Plot difference between models (substract one model from the other, showing where are the main differences that would not have been detected by the model with climatological factor). 
5. Validate both models against ground measurements (annual and monthly averages as well as single data points with my model). 
6. Neighborhood analyses: differences in solar energy potential of one neighborhood vs. another throughout the months. 


## Challenges/Questions
- What is feasible in this master thesis? I think I won't have the time to start diurnal analyses and analyze tilt angle dependency. It is a very nice idea but I noticed downscaling is a whole new research field with many studies that already did something similar. I think it will make my thesis too broad and the rest of the analyses will suffer. I prefer to focus on the high-resolution model. I still need to validate its outputs and simulate the GHI for a whole year; this takes time and I prefer to do few analyses with high quality than hurry to do too many analyses. 


## Next Steps 
- [x] monthly/seasonal/yearly aggregated surface GHI map using LUT
- [x] possibly improve runtime of surface GHI calculations
- [x] Get re-analysis data from website https://cds.climate.copernicus.eu/datasets/reanalysis-carra-single-levels?tab=overview or geostationary satellite
- ~~[ ] time-series analysis diurnal cycle: make land/ocean regions and compare the pixel output across months and daytime with Claas-3~~
- [x] look at other satellite sources: [ISCCP](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.ncdc%3AC00956&utm_source=chatgpt.com), [ISCCP description](https://essd.copernicus.org/articles/10/583/2018/?utm_source=chatgpt.com), [WUI CM SAF](https://wui.cmsaf.eu/safira/action/viewHome?utm_source=chatgpt.com), watch youtube video that explains how to select area, Himawari-8/9 AHI Level-2 Clouds
- [ ] research: Sobol sensitivity analysis on lut parameter inputs  
- [ ] Pixel wise COT and Albedo : extent the model  
- [ ] add Cloud shadow to model?

 

## Meeting Notes 

Lera meeting: 
- it's possible to hand in thesis in journal paper format; look up journal format, write 20 pages and extend to min 50 pages by adding appendix with extended literature, model parameters, additional analyses aso. 
- thesis length is 50 pages minimum, try to stay concise.
- 500€ refund for publication, possible to apply at UvA once paper is published (within 1 year of graduation)
- CLS conference in July "International conference on computational science", deadline to hand in paper is end of january
- use SURF if I need more computational power. 

Igor meeting: 
- focus on thesis is high spatial resolution, even with one snapshot a day we will still find locations where there are more clouds due to different cloud speeds 
- most interesting are cloud formations under mixed sky conditions (not total cloud cover, not clear sky)
- sombine s2 images with other sources: find COD, CBH from geostationary or ground measurements, so there will be a higher coverage and lower time-lag to s2 images 
- Common meeting with Lera 3rd October?
- Journals to publish: Remote sensing (/Remote sensing of environment). Q1 journal. Look at website for publishing process
- save supporting figures and supplementary material to depository 
- Write 10 pages paper for Remote sensing in parallel with master thesis. Start by writing long text for thesis, then cut irrelevant parts and make it shorter for paper 
