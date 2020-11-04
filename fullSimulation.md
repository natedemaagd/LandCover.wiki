This function runs all other functions in the `LandCover` package, using all default customization values. It can be used to quickly get results with minimal input by the user. It returns a list of objects, each corresponding to a function from the package. Objects in the list, therefore, can be called individually for use with the plot functions for purposes of customizing labels, colors, etc. The initial data must still be a `data.frame`, so you must still call [`rasters_to_dataframe`](https://github.com/natedemaagd/LandCover/wiki/rasters_to_dataframe) if you are beginning with individual rasters.

```r

# setup
set.seed(1)
library(LandCover); library(gridExtra); library(ggplot2); library(raster); library(foreach)
library(sp); library(tidyr); library(rgdal); library(tidyverse); library(viridis); library(ggpubr)

# create data
dat <- expand.grid(x = 1:20, y = 1:20, KEEP.OUT.ATTRS = FALSE)
dat$elevation <- with(dat, 50 + 2*x + 5*y + rnorm(nrow(dat), sd = 7))
dat$landcover <- ifelse(dat$elevation < median(dat$elevation), 1, 2)
dat[dat$x < median(dat$x) & dat$landcover == 2, 'landcover'] <- 3
dat$temp      <- with(dat, (120-0.7*(0.5*elevation + 0.3*y - 0.5*x + ifelse(landcover == 'lc1', -30, 0) + rnorm(nrow(dat)))))
dat$ET        <- with(dat, (   -0.4*(-2*temp       + 0.5*y - 1.0*x + ifelse(landcover == 'lc1', +20, 0) + rnorm(nrow(dat)))))

# run function
fullSim <- fullSimulation(data                  = dat,
                          landcover_varname     = 'landcover',
                          landcover_vec         = c(1,2),
                          landcover_invasive    = 1,
                          landcover_susceptible = 2,
                          reg_formula           = ET ~ elevation + temp,
                          error_formula         = ~x+y,
                          dep_varname           = 'ET',
                          x_coords_varname      = 'x',
                          y_coords_varname      = 'y',
                          spread_rate           = 0.05,
                          birdcell              = 0,
                          simlength             = 15,
                          simulation_count      = 100,
                          dep_var_modifier      = 0.80)
```