## Progress Update 
- My understanding of the process for diurnal analyses: 
1. Get cloud fraction/cloudiness data from geostationary satellites or re-analysis tools. Coarse spatial resolution is fine. At least 3hr temporal resolution.
2. For different seasons, look at how the cloudiness pattern changes over the course of a day. Compare land with ocean pixels. Can we observe a switch in patterns around noon time when clouds go from land to sea or vice versa? 
3. Use kriging with external drift to interpolate from coarse to fine cloudiness (use cloudiness in high-res image as external drift)
4. Compute cloudiness factor depending on solar panel orientation: for different orientations for each time-location configuration, calculate the cloudiness factor f(orientation, time_of_day, season)
5. Fit a function to this 

### GHI Simulation results for one sample month 
- April 2020, 122 (partial) images, 5 unique observation days

<img width="1000" height="600" alt="surface_ghi_mean_April2020_scale_10" src="https://github.com/user-attachments/assets/787671ff-c984-443b-8dca-8b14addd8e60" />

### Merging datasets 
-  Max temporal difference should be 15 min. Average wind speed in Bergen is 6.5 m/s throughout the year (https://de.wikipedia.org/wiki/Windgeschwindigkeit).  That means clouds can travel ~ 6 km in 15 minutes, 12 in 30 minutes


## Challenges/Questions


## Next Steps 
- [x] monthly/seasonal/yearly aggregated surface GHI map using LUT
- [x] possibly improve runtime of surface GHI calculations
- [ ] Get re-analysis data from website https://cds.climate.copernicus.eu/datasets/reanalysis-carra-single-levels?tab=overview or geostationary satellite
- [ ] time-series analysis diurnal cycle: make land/ocean regions and compare the pixel output across months and daytime with NOAA NCEP DOE RE2

## Meeting Notes 

