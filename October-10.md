## Progress Update 
- shortwave direct correction factor works now, using HORAYZON package

<img width="750" height="950" alt="Elevation_sw_dir_cor_2021-01-13_11-03-16" src="https://github.com/user-attachments/assets/161971bd-dbb1-4101-a0c6-36eb675a11aa" />

- merged cloud properties from Claas-3 with cloud_cover table 
- for lookup table : take cth_median_small and cot_median small if availble. If NaN, take cth_median_large and cth_median_large
- take cph_mean_small (if nan, take cth_mean_large): if < 1.5, set to "water", if >= 1.5, set to "ice". 

### Shadow displacement 
- for given cloud top height values 

<img width="1000" height="600" alt="cloud_shadow_displacement_hist" src="https://github.com/user-attachments/assets/c3271b3d-e2e2-4c15-8530-2ad97fecb467" />

## Challenges/Questions

## Next Steps 
- see [Trello](https://trello.com/b/06HSOUgo/masterarbeit) 
 
# Meeting Notes
