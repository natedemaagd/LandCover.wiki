This function modifies the `ggplot` function from the `ggplot2` package to make plotting rasters easy. There are three types of plots this function can make: [`continuous`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#continuous), [`categorical`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#categorical), and [`priority`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#priority). All colors default to the `viridis` color scale, which is both printer and colorblind friendly. See `?LandCoverPlot` and the examples below to see how this can be changed.

**NOTE**: This function can be called at various points in your workflow, depending on what plots are needed. For example, if you wish to plot priority maps of a cumulative change in your dependent variable, you may wish to use this function again after running [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread).


### `continuous`

The `continuous` plot is good for plotting continuous values. For example, we can use it to plot the difference between the actual and predicted `ET` values from our running example. We can change the color scheme by passing arguments to `scale_fill_continuous`, like in the second plot. If you have both positive and negative values, consider adding the option `break_at_zero = TRUE` to create a color scheme that diverges at 0.
```r
#plot predicted change in ET
LandCoverPlot(pred_values$`Predicted values raster, change`, legend_title = 'ET difference',
              font_size = 20, decimal_points = 2)

# control color scheme
LandCoverPlot(pred_values$`Predicted values raster, change`, legend_title = 'ET difference',
              font_size = 20, decimal_points = 2, break_at_zero = TRUE)
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot.png" alt="LandCoverPlot" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_changeColor.png" alt="LandCoverPlot_changeColor" width="440">


### `categorical`

The `categorical` plot is good for plotting discrete data, like a map of landcovers. We can change the colors by passing the `RColorBrewer` options, `RColorBrewer_type` and `RColorBrewer_palette`. See `?RColorBrewer` in `R` or [this](https://www.datanovia.com/en/blog/the-a-z-of-rcolorbrewer-palette/) site for all the color palettes available.
```r
# create landcover raster
lc_raster <- rasterFromXYZ(data.frame(x = dat$x, y = dat$y, z = dat$landcover))

# plot
LandCoverPlot(lc_raster, value_type = 'categorical', legend_title = 'Landcover type',
              font_size = 20)

# change direction of color palette
LandCoverPlot(lc_raster, value_type = 'categorical', legend_title = 'Landcover type',
              categorical_direction = -1, font_size = 20)
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_categorical.png" alt="LandCoverPlot_categorical" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_categorical_changeColor.png" alt="LandCoverPlot_categorical_changeColor" width="440">



### `priority`

The `priority` plot is meant to be used to break continuous values up into categories. For example, we can use the change in `ET` values from the [`continuous`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot#continuous) plot above, but break the values to create priority categories. You can specify a `priority_outlier_value` if there are outlier(s) affecting the scale of the extreme categories. See the function documentation `?LandCoverPlot` for all the options you have for this type of plot. You can customize things like the number of priority categories and number of decimal places. The function is geared toward applications like this, where there will be some pixels that change values and others that don't. The default color scheme is rainbow, with values of 0 being grayed out. If you customize the colors, the first color specified will be the color of the "No change" pixels.
```r
# plot change in ET priority categories with flipped colors
LandCoverPlot(pred_values$`Predicted values raster, change`, value_type = 'priority', decimal_points = 2,
              legend_title = 'Change in ET', font_size = 20, flip_colors = TRUE)

# choose custom colors
LandCoverPlot(pred_values$`Predicted values raster, change`, value_type = 'priority', decimal_points = 2,
              priority_colors = c('lightgray', rainbow(5)),
              legend_title = 'Change in ET', font_size = 20)

# specify an outlier cutoff value and flip colors
LandCoverPlot(pred_values$`Predicted values raster, change`, value_type = 'priority', decimal_points = 2,
              legend_title = 'Change in ET', font_size = 20, priority_outlier_value = -1.4, flip_colors = TRUE)
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_priority.png" alt="LandCoverPlot_priority" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_priority_changeColor.png" alt="LandCoverPlot_priority_changeColor" width="440">
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_priority_outlier.png" alt="LandCoverPlot_priority_outlier" width="440">