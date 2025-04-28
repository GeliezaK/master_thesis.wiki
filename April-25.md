## Progress Update
- retrieve data from MOD09GA and extract cloud data using sample script
- temporal resolution is daily per satellite (twice a day when combining Terra and Aqua): MOD09GA is a daily product, and only one observation per day is kept (the one with the highest coverage, best quality and least cloudiness). See MOD09 User Guide: 
[MOD09_User_Guide_V6.pdf](https://github.com/user-attachments/files/19665094/MOD09_User_Guide_V6.pdf)
- timestamp of acquisition time is not provided in dataset on EE. Only the day of acquisition is indicated, the time is always set to midnight. It is not possible to reconstruct time of acquisition. 
- plotted missing values for whole period: good coverage for 2002-2024 (> 95%)

![image](https://github.com/user-attachments/assets/6c6b037a-8252-4a5d-84dc-7f8a7918438d)

----------

- some notes on alternative satellite data: 

|Dataset | description | temporal res. | spatial res.|time range| 
|--|--|--- |---|---|
|MOD35_L2|cloud mask, not available on GEE|6 hours (combine Terra + Aqua)| 1km | 2000/2002 - present|
|MOD09GA |surface reflectance, has two cloud masks | twice daily without timestamp | 1 km| 2000/2002 - present|
|Cloud Score + S2_Harmonized V1 |Sentinel 2 based, destinction between clear ("usable") and occuled pixels|10 days?|10 m| 2015-present|
|GFS (Global Forecast System 384-hour predictions)|model outputs for weather forecasting|6 hours|27 km|2015-present|
|NCEP-DOE | | 6 hours|278 km|1979-present|
|NOAA CDR PATMOSX| Cloud properties, reflectance and brightness|daily|11km|1979-2022|
|RTMA | total cloud cover variable | 1 hour| 2.5 km|2011-2025|
|Sentinel-2 Cloud Probability | probability that pixel is cloudy |5 days|10 m|2015-present|
|Sentinel-5P NRTI CLOUD (near real time/offline)|cloud properties|2 days|1.1km|2018-present|
|USGS Landsat 4 L2C2T1-2|surface reflectance data | 16 days|30 m|1982-1993|
|USGS Landsat 5 L2C2T1-2|surface reflectance data |16 days|30 m|1984-2012|
|USGS Landsat 7 L2C2T1-2|surface reflectance data |16 days |30 m|1999-2024|
|USGS Landsat 8 L2C2T1-2|surface reflectance data|16 days|30 m|2013-present|
|USGS Landsat 9 L2C2T1-2|surface reflectance data|16 days|30 m| 2021-present|

- MOD09GA cloud mask notes: The bits 0-1 are better to detect cloud coverage as they are based on MOD35 cloud mask product. The internal algorithm (bit 10) uses fewer bands (only 2 instead of 22 for Cloud Mask algorithm) and has lower confidence.
- apply new combined cloud mask: combination of internal cloud flag (bit 10) and cloud mask from MOD35 (bits 0-1) (see Ji, 2018), set observations to "cloudy", "clear" or "uncertain" (if two cloud masks disagree + missing values). 
 - plotted "uncertain" values for each pixel over whole time range (cmp. Babar et al 2018, Figure 4)

![uncertain_values_bergen_roi](https://github.com/user-attachments/assets/28016806-5b9b-46b3-86d1-d7c11ba6cd2b)

-----------

- Sources to compare model output with other models/real production data: 

|Data source| Description | Area covered|Access method|
|-----------|-------------|--------------|-------|
|Global Solar Atlas|solar resource and PV potential global| 60° north to 55°south (Bergen area not fully covered) | Global solar atlas webside, open access| |
|GSEE Globa Solar Energy Estimator| Solar Energy simulation library in python | global| [Documentation](https://gsee.readthedocs.io/en/latest/) |
|NASA Power|Online resource for prediction of worldwide energy resources, e.g. solar short term irradiance, aggregated daily, monthly, hourly or yearly|global|[website](https://power.larc.nasa.gov/data-access-viewer/)|
|PVGIS dataset|European commission data for solar irradiance| up to 65° North - Bergen covered | [Website](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/pvgis-data-sources-calculation-methods_en)|
|Surface Solar Radiation Dataset - Heliosat (SARAH)|EU satellite based dataset | 65° North - 65° south| [Website](https://data.europa.eu/data/datasets/eo-eum-cm-mult-sarah_v002?locale=en)|

-------- 

- Example for climatology of cloud cover in Bergen with seasonal, monthly and yearly averages : Pardig et al (2014): Decadal variability of clouds, solar radiation and temperature at a high-latitude coastal site in Norway 
- Example of regional cloud climatology over Poland: Kortaba (2016): Regional high-resolution cloud climatology based on MODIS cloud detection data
- Explanation of Clear Sky index calculation and calculating solar irradiance from cloud cover (normalized by clear sky conditions): Lohmann et al (2016): Local short-term variability in solar irradiance 
- Calculate clear sky with Ineichen-Perez model with e.g. [PVlib](https://pvlib-python.readthedocs.io/en/stable/reference/generated/pvlib.clearsky.ineichen.html) in Python
- source of Bergen GHI measurements: [World Radiation Data Center (Russia)](http://wrdc.mgo.rssi.ru/) (available until 2014 only), [Meterological Institute MET, Frost API](https://frost.met.no/howto.html) (have GHI hourly mean data from Florida UiB), [Copernicus](https://ads.atmosphere.copernicus.eu/datasets/cams-solar-radiation-timeseries?tab=overview) (satellite-derived)

| 80x80km | 20x20km| 10x10km|
|---------|--------|--------|
|![roi_80x80km_Bergen](https://github.com/user-attachments/assets/68a5a597-dc0e-4bf7-ac09-f0b6bcef8514)|![roi_20x20km_Bergen](https://github.com/user-attachments/assets/ace50d67-3838-42e4-a5c2-78e2b9f73bd9)|![roi_10x10km_Bergen](https://github.com/user-attachments/assets/c29d3cee-d486-4f0d-8e39-e24dc3324e7d)|


## Challenges/Questions
- Problem: there is no way to extract the time of acquisition for the observations in MOD09GA dataset on GEE. There is only one observation per satellite per day, so the data are not suitable for diurnal analyses. 
- Spatial resolution of MOD09GA is too low (1km) if I want to compare with rooftop PV potential. The Sentinel-2 based dataset with resolution 10-60m would be much better. However, its temporal resolution is only 5 days and historical coverage only since 2015. I could focus more on seasonal analyses and drop diurnal analyses. 
- Where to get measured GHI data in Bergen to calculate cloud attenuation factor?
- Discuss draft research proposal
- Simplifying assumptions for rooftop PV modelling: no shade (?), flat horizontal roofs, orientation towards the sun, 100% availability of rooftop surface (or some constant factor), otherwise too much for the scope of this project
- If I make this about rooftop PV potential, I might want to define a smaller area around Bergen than currently 80x80km. At least for rooftop analyses, I could instead take 10x10 - 20x20 km, so just arund the most densely populated Bergen area. 

## Next steps 


- pick a satellite dataset (see above) and start analyses. How suitable is Sentinel-2 based dataset?
#### Administrative
- submit research proposal to Lera and then on Canvas
- find 2nd Assessor for examinations committee
- update h11 module in requirements.txt to version h11>=0.16.0 if it does not break things
#### Analyses 
- plot total cloud cover over seasons and months over all years (Kortaba, 2016: Figure 2)
- plot total cloud cover in the region over the course of a year (averaged over all years)(Kortaba, 2016: Figure 3)
- plot cloud coverage averaged over year for each pixel (Kortaba, 2016: Figure 6), the same for each season/month?
#### Research open questions
- What are possible models to calculate solar irradiance based on cloud cover? Which model is best for this project?
- Any datasets to get measured GHI in Norway, Bergen? To calculate the cloud attenuation factor.
- What are suitable datasets to retrieve rooftop area for my ROI? How to convert total available rooftop area to usable rooftop area?


# Notes
