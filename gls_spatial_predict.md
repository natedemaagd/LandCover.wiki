The function `gls_spatial_predict` is used to predict values for a given landcover using results from [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial). There are two main purposes of this function:
1. to predict the future values of the dependent variable after a change in landcover, and
1. to predict expected values of the dependent variable given present-day landcover. This is important because you'll want to compare future expected values of the variable to present-day *expected* values of the function to get a better idea of the changes that might occur as landcover changes. Comparing future predicted values with today's *actual* (measured) values may result in unexpected changes because of measurement error, omitted variables, landcover mis-assignment, etc. The functions in this package will of course work whether you follow this suggestion or not.

To run this code, you'll need some of the same packages we used in [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial), along with the data we made in that example.
```r
set.seed(1)
library(LandCover); library(ggplot2); library(foreach)
```

There are two options for what is returned by this function: ([**1**](https://github.com/natedemaagd/LandCover/wiki/gls_spatial_predict#1-use-the-function-to-return-a-vector-of-predicted-values)) a vector of predicted values you can add to your dataset, or ([**2**](https://github.com/natedemaagd/LandCover/wiki/gls_spatial_predict#2-use-the-function-to-return-a-raster-of-predicted-values)) a raster. We'll show both in this tutorial.




### 1. Use the function to return a vector of predicted values

Since we already have the data, let's predict the values of the present-day value of `ET` in our example. We specify the dataset, regression results, and the name of the landcover variable in our data. The last parameter, `landcover_val`, accepts either a specific landcover code (i.e. if you want to get predicted values for each pixel after that landcover spreads), or the character string `'ALL'`. We specify `'ALL'` here, which returns a predicted value for each pixel according to its current landcover value.
```r
dat$ET_predicted_ALL <- gls_spatial_predict(data = dat, reg_results = regression_results,
                                            landcover_varname = 'landcover', landcover_val = 'ALL')
```
In the example code above, we add a vector called `ET_predicted_ALL` to our `dat` data. The reason we would want the predicted values for the current landcover is because it will provide a better comparison to the predicted values we'll get once we change the landcover. If, instead, we compared *actual* current-day values to future predicted values, we might get some strange results due to measurement error, omitted variables, etc.

If you want, you can check how good of a fit your predicted values are before you continue. All we do is plot the residuals with the code below.
```r
plot_PredictedVsActual <- ggplot(data = dat) +
  geom_histogram(aes(x = ET - ET_predicted, fill = as.character(landcover), color = as.character(landcover)),
                 alpha = 0.5, bins = 40) +
  geom_vline(xintercept = 0, linetype = 'longdash') +
  labs(x = TeX('$ET - \\widehat{ET}$'), y = 'Number of pixels', fill = 'Landcover', color = 'Landcover')

plot_PredictedVsActual
```

<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/plot_PredictedVsActual.png" alt="plot_PredictedVsActual" width="600">

Overall, we see the model does a good job for both landcover types, with all predicted `ET` values, <img src="https://render.githubusercontent.com/render/math?math=\widehat{ET}">, being within +/-10 units of actual `ET`. This function can also be used to give predicted values, assuming a single landcover covers the entire raster. For instance, if we're concerned only about landcover type `1` (perhaps it's an invasive species that alters `ET` and therefore aquifer recharge, for example), we may just want to get predicted values of `ET` for that landcover assuming it invades each pixel. In that case, we can get predicted values for each pixel with a single line of code:
```r
dat$ET_predicted_lc1 <- gls_spatial_predict(data = dat, reg_results = regression_results,
                                            landcover_varname = 'landcover', landcover_val = 1)
```
All this does is add another column to `dat` with the predicted values of `ET`, assuming each pixel has landcover `1`.




### 2. Use the function to return a raster of predicted values

If you want to plot the results, or you prefer to work with raster calculations, you may opt to return a `raster` object rather than a vector of values. This requires the use of additional parameters in the function, namely `return_raster`, `x_coords`, and `y_coords`. We simply specify `return_raster = TRUE`, which tells the function we want a raster (by default, the function will return a vector), and the names of the `x` and `y` coordinates in the data.
```r
# predict ET assuming all pixels are landcover type 1, return raster
ET_predicted_lc1_raster  <- gls_spatial_predict(data = dat, reg_results = regression_results,
                                                landcover_varname = 'landcover', landcover_val = 1,
                                                return_raster = TRUE, x_coords = dat$x, y_coords = dat$y)

# do the same thing, but get predicted values assuming no change in landcover (i.e. specify landcover value as 'ALL')
ET_predicted_ALL_raster  <- gls_spatial_predict(data = dat, reg_results = regression_results,
                                                landcover_varname = 'landcover', landcover_val = 'ALL',
                                                return_raster = TRUE, x_coords = dat$x, y_coords = dat$y)

# create raster with difference between the two rasters above
ET_predicted_diff <- ET_predicted_lc1_raster - ET_predicted_ALL_raster

# plot the difference raster
plot(ET_predicted_diff)
```

![ET_predicted_change_raster](https://github.com/natedemaagd/LandCover/blob/master/Figures/ET_predicted_change_raster.png)