The function `gls_spatial_predict` is used to predict values for a given landcover using results from [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial). There are two main purposes of this function:
1. to predict the future values of the dependent variable after a change in landcover, and
1. to predict expected values of the dependent variable given present-day landcover. This is important because you'll want to compare future expected values of the variable to present-day *expected* values of the function to get a better idea of the changes that might occur as landcover changes. Comparing future predicted values with today's *actual* (measured) values may result in unexpected changes because of measurement error, omitted variables, landcover mis-assignment, etc. The functions in this package will of course work whether you follow this suggestion or not.

To run this code, you'll need some of the same packages we used in [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial).
```r
set.seed(1)
library(LandCover); library(ggplot2); library(foreach)
```

Since we already have the data, let's predict the values of the present-day value of `ET` in our example. Note that we want to get the predicted value for the current landcover in each pixel, so we have to do a bit of work to make sure we return a value from the appropriate landcover regression result.
```r
dat$ET_predicted <- foreach(i = 1:nrow(dat), .combine = 'c') %dopar% {
  
  gls_spatial_predict(data = dat[i,], reg_results = regression_results, landcover = dat[i,'landcover'])
  
}
```
What this code does is add a vector called `ET_predicted` to our `dat` data. It runs in a parallel `foreach` loop, and the command `.combine = 'c'` ensures the result is returned as a vector instead of a list. This loop goes through each row of `dat` and applies the `gls_spatial_predict` function using the regression results we got from `gls_spatial`. Note that, normally, we give a specific landcover value in the third argument to apply a predicted value for a pixel should that landcover invade it. However, here, we want the predicted `ET` value with whatever landcover exists there *today*, so we tell the function to use whatever landcover exists at pixel `i` (that is, the value at row `i` and column `landcover` of the data).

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

Overall, we see the model does a good job for both landcover types, with all predicted `ET` values being within +/-10 units of actual `ET`. This use of the `gls_spatial_predict` function is more complicated than we use to predict values for a single landcover. For instance, if we're concerned only about landcover type `1` (perhaps it's an invasive species that alters `ET` and therefore aquifer recharge, for example), we may just want to get predicted values of `ET` for that landcover. In that case, we can get predicted values for each pixel with a single line of code:
```r
dat$ET_predicted_lc1 <- gls_spatial_predict(data = dat, reg_results = regression_results, landcover = 1)
```
All this does is add another column to `dat` with the predicted values of `ET`, assuming each pixel has landcover `1`.