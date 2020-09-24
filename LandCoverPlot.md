This function modifies the `ggplot` function from the `ggplot2` package to make plotting rasters easy. There are three types of plots this function can make: [`continuous`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#continuous), [`categorical`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#categorical), and [`priority`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#priority).


### `continuous`

The `continuous` plot is good for plotting continuous values. For example, we can use it to plot the difference between the actual and predicted `ET` values from our running example. We can change the color scheme by passing arguments to `scale_fill_continuous`, like in the second plot.
```r
# plot predicted ET
LandCoverPlot(ET_predicted_diff, legend_title = 'ET difference')

# control color scheme
LandCoverPlot(ET_predicted_diff, legend_title = 'ET difference', low = 'blue', high = 'red')
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot.png" alt="LandCoverPlot" width="400">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_changeColor.png" alt="LandCoverPlot_changeColor" width="400">


### `categorical`

The `categorical` plot is good for plotting discrete data, like a map of landcovers. We can change the colors by passing the `RColorBrewer` options, `RColorBrewer_type` and `RColorBrewer_palette`.
```r
# create landcover raster
lc_raster <- rasterFromXYZ(data.frame(x = dat$x, y = dat$y, z = dat$landcover))

# plot
LandCoverPlot(lc_raster, value_type = 'categorical', legend_title = 'Landcover type')

# change color palette
LandCoverPlot(lc_raster, value_type = 'categorical', legend_title = 'Landcover type', RColorBrewer_palette = 'set3')
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_categorical.png" alt="LandCoverPlot_categorical" width="600">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_categorical_changeColor.png" alt="LandCoverPlot_categorical_changeColor" width="600">