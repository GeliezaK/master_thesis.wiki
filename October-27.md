# Questions for the meeting 
### Annual/monthly modeling of solar irradiance values.
-  My plan so far: I have three models (one with high spatial resolution (10m) and monthly mean cloud frequencies, one with monthly mean attenuation from clouds measured from Florida (no spatial variability, same for entire study area), one with annual attenuation factor from external source or Florida (same for entire study area)). For each model, I add some stochastic term, e.g. derived from the variance of cloud cover in satellite measurements or ground stations. 
- Compute cloud attenuation factor from LUT/ground measurements: get from cloud frequency -> attenuation factor (0-1)
- Compute daily solar irradiance from Graham et al (1988) to generate synthetic daily solar irradiance from monthly attenuation factors. Do this per pixel and then aggregate monthly and annually (sum) for each model.
- Get hourly mean GHI data from Florida and Flesland, aggregate daily, monthly and annually for comparison with models (9 years of measurements available 2015/08 in Flesland and 2017/08 for Florida)
- Generate several synthetical years for each model (N=100-1000). Use probabilities for sky classes (clear/mixed/overcast) to draw for each day: If clear, use clear-sky irradiance, if overcast, use cloud attenuation factor for overcast days (same for whole region), if mixed, use spatially resolved cloud frequencies and turn into cloud attenuation factor (0-1). 
- Compare distributions of ground measurements / modeled data: Mann-Whitney, Kolmogorov-Smirnov and/or compare statistics (mean, variance) with bootstrap-tests

### Open questions
- Compare daily or monthly values? Monthly has 9 observations (from 9 years), daily 9*30 =270 observations, more statistical power? But model inputs are given at monthly resolution
- I think generation of hourly values with Graham and Hollands (1990) approach is not necessary if I compare only daily or monthly means. 
- How to add stochastic variability, e.g. draw for each pixel from Beta distribution with measured mean m and variance v? 
- How to compare models: Mann-Whitney, Kolmogorov-Smirnov and/or compare statistics (mean, variance) with bootstrap-tests, permutation tests. What to test: distribution, mean, median, variance?

# Meeting notes