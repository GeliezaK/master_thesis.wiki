## Progress Update
- Distribution of cloud cover values (whole region percentage of cloudy pixels) 
![total_cloud_cover_s2_histogram](https://github.com/user-attachments/assets/2b5ff3fe-7ed1-4ac4-93ea-34bea4faaf99)

- classification into sky types according to cloud cover: 


| Sky Type | Cloud Cover | Alltime percentage | Contribution to overall GHI*|
|---------|--------|-----| ------------|
|clear | < 5 % | ~ 10%| ~ 45%|
|mixed | 5 - 89 %| ~ 35%| ~ 35%|
|overcast | >= 90% | ~ 55%| ~ 20%|


- * with constant CAF mixed = 0.3, overcast = 0.1, GHI = GHI_clear * CAF

- Sky types per month: 
![sky_types_monthly](https://github.com/user-attachments/assets/64694243-8190-4afa-97e9-56b9a6a9b06f)



## Challenges/Questions

## Next Steps
- Build first model until 1st July: 
- [ ] identify overcast and clear-sky days 
- [ ] fix some cloud attenuation factor for overcast days 0.1 or so
- [ ] get some CAF for clear days, 
- [ ] calculate shadow, ground level GHI = GHI_clear * CAF 
- [ ] analyze effect of overcast days/clear sky days on the whole solar energy production 

# Meeting Notes 