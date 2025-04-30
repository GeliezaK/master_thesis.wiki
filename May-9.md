## Progress Update 
- reasons to use Landsat 4-9 data : 1. more historical data, 2. approximately the same temporal resolution as Sentinel-2 if multiple satellites combined, 3. higher quality of cloud flags because thermal bands are used, making it possible to use this data for cloud detection without verification from ground measurements. 4. more information on type of cloud (cirrus or normal cloud or cloud shadow), 4. more information in dataset such as time of observation, altitude, sun azimuth, sun elevation, quality of observation etc. 
- reasons to use Sentinel-2 data: 1. more observations (8000 vs. 4000 from all landsat satellites), 2.  only cloud probability is needed, cirrus cloud can be omitted. 3. Can verify if pixels are snow using ground measurements from Florida, 4. higher spatial resolution! 5. Higher temporal resolution
- Landsat Collection 2 Level 2 data excludes all data with <76° solar zenith angle, that excludes all winter and large parts of the spring and autumn months. Use Level 1 data instead with Landsat's simple cloud algorithm. 
- landsat and sentinel both pass the Bergen area around 13:00 - 15 local time (summer vs. winter time) --> diurnal analyses do not make sense. 
- elevation of cirrus clouds is 7000 - 9500 m above sea level [(Wikipedia)](https://en.wikipedia.org/wiki/Cirrus_cloud)

## Challenges/Questions

## Next Steps
- use Sentinel-2 data to generate cloud mask. 

# Meeting Notes