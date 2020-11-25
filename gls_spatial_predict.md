The function `gls_spatial_predict` is used to predict values for a given landcover using results from [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial). There are two main purposes of this function:
1. to predict the future values of the dependent variable after a change in landcover, and
1. to predict expected values of the dependent variable given present-day landcover. This is important because you'll want to compare future expected values of the variable to present-day *expected* values of the function to get a better idea of the changes that might occur as landcover changes. Comparing future predicted values with today's *actual* (measured) values may result in unexpected changes because of measurement error, omitted variables, landcover mis-assignment, etc. The functions in this package will of course work whether you follow this suggestion or not.

To run this code, you'll need some of the same packages we used in [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial), along with the data we made in that example.
```r
set.seed(1)
library(LandCover); library(ggplot2); library(foreach)
```

The function returns a list of six objects: (1) a vector of the predicted values of the dependent variable given current landcover; (2) a vector of the predicted values of the dependent variable assuming invasion of all susceptible landcovers; (3) a vector of the change in predicted values; (3) - (6) rasters corresponding to the vectors (1) to (3).

NOTE: all landcovers that are not invasive or susceptible are given the original values of their dependent variable as their predicted value. This prevents issues when plotting the data, since we do not want to see a change in values for landcovers not being considered in the analysis. Doing this instead of giving them a value of `NA` helps to plot the rasters, where we usually want to color missing values differently than values of 0.

The function needs to know our dataset, the regression results from `gls_spatial()`, the name of the landcover variable in the data, what landcover is invasive, what landcover(s) are susceptible to invasion, the name of the dependent variable, and the names of the columns specifying the spatial coordinates within the data. Let's assume landcover `1` is invasive, landcover `2` is susceptible to invasion by landcover `1`, and landcover `3` is unaffected. We can also adjust the values of the covariates in invaded pixels using the `val_adjustment` option. Here, we say that the `temp` variable changes to a value of 80 for all invaded pixels, which is used when predicting new values of the dependent variable of invaded pixels..
```r
pred_values <- gls_spatial_predict(data = dat, regression_results = regression_results,
                                   landcover_varname = 'landcover', landcover_invasive = 1, landcover_susceptible = 2,
                                   dep_varname = 'ET', x_coords_varname = 'x', y_coords_varname = 'y',
                                   val_adjustment = list('temp', 80))
```
Let's first look at how well the model predicted `ET` given the current landcover.
```r
plot_PredictedVsActual <- ggplot(data = dat) +
  geom_histogram(aes(x = ET - ET_predicted, fill = as.character(landcover), color = as.character(landcover)),
                 alpha = 0.5, bins = 40) +
  geom_vline(xintercept = 0, linetype = 'longdash') +
  labs(x = TeX('$ET - \\widehat{ET}$'), y = 'Number of pixels', fill = 'Landcover', color = 'Landcover')

plot_PredictedVsActual
```

<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/plot_PredictedVsActual.png" alt="plot_PredictedVsActual" width="600">

Overall, we see the model does a good job for both landcover types, with all predicted `ET` values, <img src="https://render.githubusercontent.com/render/math?math=\widehat{ET}">, being within +/-6 units of actual `ET` (or, within about 10% of the median value of ET). Note that, for landcover `3`, all residuals are 0. This is because it is not susceptible to invasion and thus its `ET` values do not change. The predicted `ET` values are thus simply the actual current values of `ET` for that landcover type.

In the figure below, we plot the predicted change in `ET` after landcover `1` fully invades. Note that `ET` does not change in the areas that either originally had a landcover value of `1`, or have a landcover value of `3` which we assumed was not susceptible to invasion.

```r
ggplot() + geom_raster(aes(x = dat$x, y = dat$y, fill = pred_values$`Predicted values, change`)) + labs(fill = 'Change in ET')
```

![ET_predicted_change_raster](https://github.com/natedemaagd/LandCover/blob/master/Figures/ET_predicted_change_raster.png)