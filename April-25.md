## Progress Update
- retrieve data from MOD09GA and extract cloud data using sample script
- temporal resolution is daily per satellite (twice a day when combining Terra and Aqua): MOD09GA is a daily product, and only one observation per day is kept (the one with the highest coverage, best quality and least cloudiness). See MOD09 User Guide: 
[MOD09_User_Guide_V6.pdf](https://github.com/user-attachments/files/19665094/MOD09_User_Guide_V6.pdf)
- timestamp of acquisition time is not provided in dataset on EE. Only the day of acquisition is indicated, the time is always set to midnight. It is not possible to reconstruct time of acquisition. 
- plotted missing values for whole period: good coverage for 2002-2024 (> 95%)
- The bits 0-1 are better to detect cloud coverage as they are based on MOD35 cloud mask product. The internal algorithm (bit 10) uses fewer bands (only 2 instead of 22 for Cloud Mask algorithm) and has lower confidence.
- apply new cloud mask: combination of internal cloud flag and cloud mask from MOD35 (see Ji, 2018), set observations to "cloudy", "clear" or "uncertain" (including missing values). 
 

## Challenges/Questions
- Problem: there is no way to extract the time of acquisition for the observations. There is only one observation per satellite per day, so the data are not suitable for diurnal analyses.

## Next steps 

- ask in earthdata forum where exactly is the relationship between MOD35 cloud mask bits 1-2 and MOD09GA cloud state bits 0-1
- Analyze fraction of "uncertain" values for each pixel, year, month and season. 
- write research proposal (get access to Canvas course to view template)
- plot missing values averaged over months, year, season and month of year 
- plot missing values for each pixel (see Babar et al 2018, Figure 4) 
- focus on seasonal analyses and day-to-day variation 
- plot total cloud cover over seasons over all years (Kortaba, 2016: Figure 2)
- plot total cloud cover in the region over the course of a year (averaged over all years)(Kortaba, 2016: Figure 3)
- plot cloud coverage averaged over year for each pixel (Kortaba, 2016: Figure 6), the same for each season/month?
- plot inter-annual stability (see Babar et al 2018, Figure 2 and 3) 
- improve setup: make virtual environment start automatically each time I open the folder 
- analyze annual energy potential: calculate solar irradiance based on cloud cover, estimate area of roofs useable for PV panels


# Notes
