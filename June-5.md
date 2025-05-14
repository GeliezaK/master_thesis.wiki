## Progress Update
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


## Challenges/Questions

## Next Steps
- add error bars to monthly aggregated plot 
- compute statistical tests for each month: Hypothesis that the satellite cloud cover is from the same distribution as mean/middle ground measured cloud cover 
- plot cloud cover from satellite data next to cloud cover according to ground measurements for each month for each year. 
- start working on high res cloud map; does data seem plausible? Do I need to filter out snowy days? 
- read literature
- look for geostationary satellites for daily analyses

# Meeting Notes