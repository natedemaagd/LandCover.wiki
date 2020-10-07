This function runs a simulation of the spread of landcover and the associated changes to the dependent variable. The length of the simulation is specified by the user, along with the number of bootstrap iterations. It returns lists of rasters: (1) a list of landcover rasters; (2) a list of dependent variable rasters; and, optionally, (3) a list of modified dependent variable rasters. For this last list, a modifier (scalar) can be provided in the function to modify the dependent variable results. For example, your dependent variable may be ET, which you may want to convert to water yield or recharge.

In the code below, we create a raster of the landcover data, then run the simulation using results from the `gls_spatial_predict` function. Since a `dep_var_modifier` is provided, the function yields a list of three lists as described above.

```r
# get landcover raster
lc_raster <- rasterFromXYZ(dat[c('x', 'y', 'landcover')])

# run landcover simulation
landcover_sim <- LandCoverSpread(infest_val = 1, suscep_val = 2, spread_rate = 0.05, birdcell = 0, simlength = 10,
                                 simulation_count = 100,  lc_raster = lc_raster,
                                 dep_var_raster_initial = pred_values$`Predicted values raster, current landcover`,
                                 dep_var_raster_pred = pred_values$`Predicted values raster, post-invasion`,
                                 dep_var_modifier = 0.80, silent = TRUE)
```