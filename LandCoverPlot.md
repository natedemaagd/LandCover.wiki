This function modifies the `ggplot` function from the `ggplot2` package to make plotting rasters easy. There are three types of plots this function can make: `continuous`, `categorical`, and `priority`.


### `continuous`

The `continuous` plot is good for plotting continuous values. For example, we can use it to plot the difference between the actual and predicted `ET` values from our running example. We can change the color scheme by passing arguments to `scale_fill_continuous`, like in the second plot.
```r
# plot predicted ET
LandCoverPlot(ET_predicted_diff, legend_title = 'ET difference')

# control color scheme
LandCoverPlot(ET_predicted_diff, legend_title = 'ET difference', low = 'blue', high = 'red')
```
![LandCoverPlot](https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot.png)
![LandCoverPlot_changeColor](https://github.com/natedemaagd/LandCover/blob/master/Figures/LandCoverPlot_changeColor.png)
