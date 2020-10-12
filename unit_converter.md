This function converts all `dep_var` raster values from [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread) according to the conversion value specified by the user. This would be used if, for example, your dependent variable was evapotranspiration, and you wanted to convert it to water yield per day per acre.

If a modifier was included in the simulation (i.e. `dep_var_modified` was specified), this function will convert those raster values as well by default. If a dependent variable modifier was not used, then you must specify `dep_var_modified = FALSE` in this function.

Using the function is easy. You simply provide the results from [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread) as an input, as well as the value of the unit conversion to be done.

```r
# multiply all dep_var raster values by 2
landcover_sim_units_converted <- unit_converter(LandCoverSpread_results = landcover_sim, unit_conversion_factor = 2)
```