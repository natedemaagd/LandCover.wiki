This function modifies the `ggplot` function from the `ggplot2` package to make plotting rasters easy. There are three types of plots this function can make: [`continuous`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#continuous), [`categorical`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#categorical), and [`priority`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#priority).


### `continuous`

The `continuous` plot is good for plotting continuous values. For example, we can use it to plot the difference between the actual and predicted `ET` values from our running example. We can change the color scheme by passing arguments to `scale_fill_continuous`, like in the second plot. If you have both positive and negative values, consider adding the option `break_at_zero = TRUE` to create a color scheme that diverges at 0.
```r
# plot predicted ET
LandCoverPlot(ET_predicted_diff, font_size = 15, legend_title = 'ET difference')

# control color scheme
LandCoverPlot(ET_predicted_diff, font_size = 15, legend_title = 'ET difference', low = 'blue', high = 'red')
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot.png" alt="LandCoverPlot" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_changeColor.png" alt="LandCoverPlot_changeColor" width="440">


### `categorical`

The `categorical` plot is good for plotting discrete data, like a map of landcovers. We can change the colors by passing the `RColorBrewer` options, `RColorBrewer_type` and `RColorBrewer_palette`. See `?RColorBrewer` in `R` or [this](https://www.datanovia.com/en/blog/the-a-z-of-rcolorbrewer-palette/) site for all the color palettes available.
```r
# create landcover raster
lc_raster <- rasterFromXYZ(data.frame(x = dat$x, y = dat$y, z = dat$landcover))

# plot
LandCoverPlot(lc_raster, value_type = 'categorical', legend_title = 'Landcover type', font_size = 15)

# change color palette
LandCoverPlot(lc_raster, value_type = 'categorical', legend_title = 'Landcover type', font_size = 15,
              RColorBrewer_palette = 'Set3')
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_categorical.png" alt="LandCoverPlot_categorical" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_categorical_changeColor.png" alt="LandCoverPlot_categorical_changeColor" width="440">



### `priority`

The `priority` plot is meant to be used to break continuous values up into categories. For example, we can use the change in `ET` values from the [`continuous`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#continuous) plot above, but break the values to create priority categories. You can specify a `priority_outlier_value` if there are outlier(s) affecting the scale of the extreme categories.
```r
# plot
LandCoverPlot(ET_predicted_diff, value_type = 'priority', decimal_points = 2, legend_title = 'Change in ET',
              font_size = 15)

# choose custom colors
LandCoverPlot(ET_predicted_diff, value_type = 'priority', decimal_points = 2, legend_title = 'Change in ET',
              font_size = 15, priority_colors = c('black', 'tan', 'orange', 'blue', 'gray', 'limegreen'))

# specify an outlier cutoff value
LandCoverPlot(ET_predicted_diff, value_type = 'priority', decimal_points = 2, legend_title = 'Change in ET',
              font_size = 15, priority_outlier_value = 1)
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_priority.png" alt="LandCoverPlot_priority" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_priority_changeColor.png" alt="LandCoverPlot_priority_changeColor" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_priority_outlier.png" alt="LandCoverPlot_priority_outlier" width="440">

See the function documentation `?LandCoverPlot` for all the options you have for this type of plot. You can customize things like the number of priority categories and number of decimal places. The function is geared toward applications like this, where there will be some pixels that change values and others that don't. The default color scheme is rainbow, with values of 0 being grayed out. If you customize the colors, the first color specified will be the color of the "No change" pixels.