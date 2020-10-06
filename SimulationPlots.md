This function creates plots of the spread of landcover and the dependent variable, from a list created by [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread). See `?SimulationPlots` or the code below for the customization options.

```r
# create plots
simulation_plots <- SimulationPlots(sim_results = landcover_sim, infest_val = 1, dep_var_label = 'Change in ET',
                                    dep_var_modified_label = 'Change in\nmodified ET',
                                    font_size = 15, color_labels = c('ET', 'Modified ET'), flip_colors = TRUE)
```

The function returns a list with four elements
1. A line graph showing the change in the dependent (and, if present, the modified dependent variable) over time.
1. A list of landcover plots, showing the spread of the invasive landcover over time.
1. A list of dependent variable plots, showing the change in the dependent variable over time
1. A list of modified dependent variable plots, showing the change in the modified dependent variable over time.

You can plot any of the individual objects, or combine them into a grid like so:

```r
# plot line graphs
line_graph <- plot(simulation_plots$line_graph)
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/SimulationPlot_LineGraph.png" alt="SimulationPlot_LineGraph" width="600">


```r
# plot four landcover plots
lc_timelapse <- grid.arrange(simulation_plots$lc_plot_timelapse[[1]],
                             simulation_plots$lc_plot_timelapse[[6]],
                             simulation_plots$lc_plot_timelapse[[11]],
                             simulation_plots$lc_plot_timelapse[[16]])
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/SimulationPlot_LandcoverTimelapse.png" alt="SimulationPlot_LandcoverTimelapse" width="600">


```r
# plot four dep_var rasters
dep_var_timelapse <- grid.arrange(simulation_plots$dep_var_plot_timelapse[[1]],
                                  simulation_plots$dep_var_plot_timelapse[[6]],
                                  simulation_plots$dep_var_plot_timelapse[[11]],
                                  simulation_plots$dep_var_plot_timelapse[[16]])
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/SimulationPlot_DepVarTimelapse.png" alt="SimulationPlot_DepVarTimelapse" width="600">


```r
# plot four modified dep_var rasters
dep_var_modified_timelapse <- grid.arrange(simulation_plots$dep_var_modified_plot_timelapse[[1]],
                                           simulation_plots$dep_var_modified_plot_timelapse[[6]],
                                           simulation_plots$dep_var_modified_plot_timelapse[[11]],
                                           simulation_plots$dep_var_modified_plot_timelapse[[16]])
```
<img src="https://github.com/natedemaagd/LandCover/blob/master/Figures/SimulationPlot_DepVarModifiedTimelapse.png" alt="SimulationPlot_DepVarModifiedTimelapse" width="600">


