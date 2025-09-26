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

- Scatter plots alltime 
- Flesland simulated vs. Flesland observed (station data)

<img width="600" height="600" alt="scatter_flesland_sim_flesland_obs" src="https://github.com/user-attachments/assets/ed432d00-ee5e-4f93-b69e-61cb790acf83" />

- Florida simulated vs. Florida observed (station data)
<img width="600" height="600" alt="scatter_florida_sim_florida_obs" src="https://github.com/user-attachments/assets/02c87ef5-972c-4f89-a85e-f48eb37463f4" />

- Flesland observed vs. Florida observed (stations data) 

<img width="600" height="600" alt="scatter_flesland_obs_florida_obs" src="https://github.com/user-attachments/assets/5537f4ec-d8aa-4d26-a523-3825be700c81" />

- Flesland simulated vs. Florida simulated (note that 25% of days are overcast and model the same value for each pixel)
<img width="600" height="600" alt="scatter_flesland_sim_florida_sim" src="https://github.com/user-attachments/assets/f68d364c-088a-47fb-b533-96f58cc9f47e" />


- year 2024
<img width="800" height="400" alt="lineplot_flesland_sim_obs_doy" src="https://github.com/user-attachments/assets/c251f43a-129b-4870-8c91-421a1073e628" />

<img width="800" height="400" alt="lineplot_florida_sim_obs_doy" src="https://github.com/user-attachments/assets/e0847774-2f69-4213-89c5-83494c3c593d" />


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
