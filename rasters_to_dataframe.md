The function `rasters_to_dataframe` is intended to be used if you start with rasters of data rather than a `data.frame` object. Its usage is simple. In the example below, we create a `data.frame`, convert the individual variables into `raster`s, then use the `rasters_to_dataframe` function to convert all rasters back into a `data.frame` in a single step. Note that all rasters must have the same extent, resolution, and projection for the function to work as expected.

```r
# initialize data.frame with coordinates
dat <- expand.grid(x = 1:20, y = 1:20, KEEP.OUT.ATTRS = FALSE)


# create some data: elevation, landcover, and temp/ET dependent on elevation and landcover
dat$elevation <- with(dat, 50 + 2*x + 5*y + rnorm(nrow(dat), sd = 7))
dat$landcover <- ifelse(dat$elevation < median(dat$elevation), 1, 2)
dat[dat$x < median(dat$x) & dat$landcover == 2, 'landcover'] <- 3
dat$temp      <- with(dat, (120-0.7*(0.5*elevation + 0.3*y - 0.5*x + ifelse(landcover == 'lc1', -30, 0) + rnorm(nrow(dat)))))
dat$ET        <- with(dat, (   -0.4*(-2*temp       + 0.5*y - 1.0*x + ifelse(landcover == 'lc1', +20, 0) + rnorm(nrow(dat)))))


# create rasters using the data above
raster_terrain   <- rasterFromXYZ(dat[c('x', 'y', 'elevation')])
raster_landcover <- rasterFromXYZ(dat[c('x', 'y', 'landcover')])
raster_temp      <- rasterFromXYZ(dat[c('x', 'y', 'temp')])
raster_ET        <- rasterFromXYZ(dat[c('x', 'y', 'ET')])

# convert rasters to convert back to data.frame
dat <- rasters_to_dataframe(raster_terrain, raster_landcover, rater_temp, raster_ET)
```