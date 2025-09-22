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

## Challenges/Questions

## Next Steps 
- see [Trello](https://trello.com/b/06HSOUgo/masterarbeit) 
 
# Meeting Notes
