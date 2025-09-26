## Progress Update 
- shortwave direct correction factor works now, using HORAYZON package

<img width="750" height="950" alt="Elevation_sw_dir_cor_2021-01-13_11-03-16" src="https://github.com/user-attachments/assets/161971bd-dbb1-4101-a0c6-36eb675a11aa" />

- merged cloud properties from Claas-3 with cloud_cover table 
- for lookup table : take cth_median_small and cot_median small if availble. If NaN, take cth_median_large and cth_median_large
- take cph_mean_small (if nan, take cth_mean_large): if < 1.5, set to "water", if >= 1.5, set to "ice". 

### Cloud property information 

| Column                   | NaN Count |
|---------------------------|-----------|
| date                      | 0         |
| system:index              | 0         |
| system:time_start_small   | 0         |
| start_time_range_small    | 0         |
| cloud_cover_small         | 0         |
| system:time_start_large   | 0         |
| start_time_range_large    | 0         |
| cloud_cover_large         | 0         |
| blue_sky_albedo_median    | 369       |
| MEAN_AZIMUTH              | 26        |
| MEAN_ZENITH               | 26        |
| cot_min_large             | 5         |
| cot_max_large             | 5         |
| cot_mean_large            | 5         |
| cot_median_large          | 5         |
| cot_std_large             | 5         |
| cot_min_small             | 163       |
| cot_max_small             | 163       |
| cot_mean_small            | 163       |
| cot_median_small          | 163       |
| cot_std_small             | 163       |
| cth_min_large             | 5         |
| cth_max_large             | 5         |
| cth_mean_large            | 5         |
| cth_median_large          | 5         |
| cth_std_large             | 5         |
| cth_min_small             | 163       |
| cth_max_small             | 163       |
| cth_mean_small            | 163       |
| cth_median_small          | 163       |
| cth_std_small             | 163       |
| cph_min_large             | 5         |
| cph_max_large             | 5         |
| cph_mean_large            | 5         |
| cph_median_large          | 5         |
| cph_std_large             | 5         |
| cph_min_small             | 163       |
| cph_max_small             | 163       |
| cph_mean_small            | 163       |
| cph_median_small          | 163       |
| cph_std_small             | 163       |


### Shadow displacement 
- for given cloud top height values 

<img width="1000" height="600" alt="cloud_shadow_displacement_hist" src="https://github.com/user-attachments/assets/c3271b3d-e2e2-4c15-8530-2ad97fecb467" />

### Sample images 

<img width="600" height="500" alt="ghi_total_mixed_20180129T110309" src="https://github.com/user-attachments/assets/5c8f79c9-4bc3-46c4-a4d2-018607859e64" />

<img width="600" height="500" alt="ghi_total_mixed_20171026T110131" src="https://github.com/user-attachments/assets/55333b2d-9492-4468-a4c8-e2b674cf7528" />

<img width="600" height="500" alt="ghi_total_mixed_20170914T110639" src="https://github.com/user-attachments/assets/7474ab10-ab15-42ac-844d-e8d135629fa8" />

<img width="600" height="500" alt="ghi_total_mixed_20170827T105651" src="https://github.com/user-attachments/assets/6e80142d-1861-4085-9432-a725d086d62d" />

<img width="600" height="500" alt="ghi_total_mixed_20180628T105619" src="https://github.com/user-attachments/assets/40702d0d-ac42-408c-a2e4-300d7911c6c8" />

<img width="600" height="500" alt="ghi_total_mixed_20171001T105829" src="https://github.com/user-attachments/assets/c051ea67-d6c5-4cd5-abc0-a76d62f5af20" />


<img width="600" height="500" alt="ghi_total_mixed_20170822T105649" src="https://github.com/user-attachments/assets/6476c1fa-45b0-4390-ab23-ad9ba620dff9" />

<img width="600" height="500" alt="ghi_total_mixed_20170812T105619" src="https://github.com/user-attachments/assets/96ad7984-529f-4f0a-8e2c-7c726e4e09da" />

<img width="600" height="500" alt="ghi_total_mixed_20171014T110959" src="https://github.com/user-attachments/assets/24682fc6-e167-4b5c-a2f8-76dd93e84b69" />

- note that these images were created for "mixed" sky type with cloud coverage >1% and <99% (of the large roi). However on some days, there is no cloud present that casts a shadow over Bergen, so the Bergen roi effectively looks like a cut-out from a clear-day. Likewise, there are days with 100% cloud shadow over Bergen. 
- does it make sense for images like with very high cloud shadow percentage to calculate the clear pixels differently? The diffuse component might still be very high there?

### Validation with ground stations 

- Clean stations data as follows: 
1. Remove all stations observations with GHI > IE (larger than extraterrestrial irradiance)
--> 3 for Flesland, 14 for Florida

2. Remove data with GHI > f ∗ ICS + a, where
f = 2, a = 0 if ICS ≤ 100 W /m2
f = 1.05, a = 95 if ICS > 100 W /m
---> Removed 22 for Flesland, 21 for Florida

3. Remove data with GHI < 0 (negative GHi is not defined)
---> 0 for Flesland, 2 for Florida

4. Remove missing data (plot only where stations data not missing and model data not missing)
---> 58 simulated missing, 207 Florida observations missing, 340 Flesland observations missing

| Station  | MBE      | MAE      | RMSE     | % within ±10% | Correlation coefficient |
|----------|----------|----------|----------|---------------|------------------------|
| Flesland | 12.338   | 71.984   | 110.367  | 29.708        |0.900|
| Florida  | 73.160   | 104.915  | 152.747  | 14.367        |0.832|


- Scatter plots alltime 
- Flesland simulated vs. Flesland observed (station data)
<img width="600" height="600" alt="scatter_flesland_sim_flesland_obs_with_sky_type" src="https://github.com/user-attachments/assets/4e19ae77-06c8-47fb-a79e-7596bf417a2a" />


- Florida simulated vs. Florida observed (station data)
<img width="600" height="600" alt="scatter_florida_sim_florida_obs_with_sky_type" src="https://github.com/user-attachments/assets/2d843c50-e5d8-4e91-9dcf-5c387b6e1fa5" />


- Flesland observed vs. Florida observed (stations data) 
<img width="600" height="600" alt="scatter_flesland_obs_florida_obs_with_sky_type" src="https://github.com/user-attachments/assets/256ad887-d902-45d6-851d-1e6a69fec13c" />



- Flesland simulated vs. Florida simulated (note that 25% of days are overcast and model the same value for each pixel)

<img width="600" height="600" alt="scatter_flesland_sim_florida_sim_with_sky_type" src="https://github.com/user-attachments/assets/d5db0828-4261-463f-ab0e-39e3c4d0acce" />




|Year | **Flesland**|**Florida**|
|------|----------|-------------|
|2015 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2015" src="https://github.com/user-attachments/assets/ea2f1c66-20e4-47b7-87d0-8daa5aba5bb6" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2015" src="https://github.com/user-attachments/assets/7901367d-7651-4d1b-b2c9-6cb142d6d315" /> |
|2016 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2016" src="https://github.com/user-attachments/assets/632b0d8e-c288-44e0-87b0-d39f7aeac775" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2016" src="https://github.com/user-attachments/assets/7d6dae46-f1e8-4723-88df-1d6714f5c1ba" /> |
|2017 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2017" src="https://github.com/user-attachments/assets/c1046877-d03d-459d-b8a9-82cc2e2b449c" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2017" src="https://github.com/user-attachments/assets/91ff82b5-6c5f-4935-ba7f-506395551b45" /> |
|2018 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2018" src="https://github.com/user-attachments/assets/efca0a59-6074-4868-8046-0ef2cac5d504" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2018" src="https://github.com/user-attachments/assets/51897fa9-d48e-4907-9fe1-5a29e494ba92" /> |
|2019 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2019" src="https://github.com/user-attachments/assets/1643408a-54c5-462b-b212-f5bc343481df" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2019" src="https://github.com/user-attachments/assets/3b9ae1cc-6e66-45f7-9400-8a605b3c59e5" /> |
|2020 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2020" src="https://github.com/user-attachments/assets/cac73282-fc14-4fb9-a78d-18f99e8eae8d" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2020" src="https://github.com/user-attachments/assets/92d9047e-9cd4-418c-98c4-65a9d5423431" /> |
|2021 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2021" src="https://github.com/user-attachments/assets/020c86d0-d62d-4bc8-a88d-e10cf50f8302" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2021" src="https://github.com/user-attachments/assets/94b4a42e-86d1-4ecc-b1a3-5a8fe6ccb744" /> |
|2022 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2022" src="https://github.com/user-attachments/assets/f2f26e7a-e79a-495e-a4f9-a9d52f8ac4ba" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2022" src="https://github.com/user-attachments/assets/9053399b-bccc-4811-ab38-fc09ac7eed9a" /> |
|2023 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2023" src="https://github.com/user-attachments/assets/02f05da3-3ef1-425b-aa18-baecc986e252" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2023" src="https://github.com/user-attachments/assets/e83b712a-492f-48da-872a-2d8e2d06a421" /> |
|2024 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2024" src="https://github.com/user-attachments/assets/40363040-81b7-4d6d-a1d7-c171fe195775" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2024" src="https://github.com/user-attachments/assets/ac2a7601-6dd1-4f09-8bda-93cfae710445" /> |
|2025 | <img width="800" height="400" alt="lineplot_flesland_sim_obs_doy_2025" src="https://github.com/user-attachments/assets/2918c6ef-423e-400c-9548-d3cc6d8cc7f5" /> | <img width="800" height="400" alt="lineplot_florida_sim_obs_doy_2025" src="https://github.com/user-attachments/assets/9c2b4420-798a-49a6-aea1-46206290bf4d" /> |



## Challenges/Questions

## Next Steps 
- see [Trello](https://trello.com/b/06HSOUgo/masterarbeit) 
 
# Meeting Notes

## Meeting with Lera: 
- Defense online is discouraged - plan trip to Amsterdam for defense in person 
- Defense: Know about methods used in thesis. Questions may be concerning other methods used in similar studies: What are the advantages of this method over other methods? What would change if I applied a different method? How do these methods work? 
- re-read thesis 1-3 days before defense
- spend 1 day a week writing on the thesis or 2 hours per day. Make constant writing progress. Share draft chapters with supervisors, calculate 1 week for feedback. Don't wait until December with asking for feedback, there will be exams and the holidays
- Have half of thesis finished before November
- Ask data owners in Florida about unreasonable data: >1000 G/Wm² or negative values: what is the issue? 
- possible errors of the source: dust/dirt on sensors from urban surroundings --> sensor quality will decay over time. Check this. Shade of tree or surrounding buildings --> Check correlation with different times of day to see if there is a sudden drop in quality : this will be the shade of a building. 
- remove outliers due to errors from data before correlation 
