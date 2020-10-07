Each numbered section represents a separate function to be created. A green check :heavy_check_mark: indicates that function is completed and the test version is available in the `LandCover` package. Construction symbols :construction: indicate the function is being worked on, and a red sign :no_entry: means the function has not been started yet.

1. :construction: Input requirements from user
   * Rasters of all dependent and independent variables
      * If needed, USER needs to adjust extent, resolution, and projection of input rasters so they match one another
   * Define dependent and independent variables for regression
   * Define which land covers are spreading, and which are susceptible to the spread
      * Since the inputs will be rasters, the land covers should be numerically coded, but the code should automatically be able to accept character strings (e.g. “Non-native forest”) as inputs as well
   * Spread rate of non-native land covers,  <img src="https://render.githubusercontent.com/render/math?math=r_s\in [0,1]">
   * Recharge ratio: the ratio of water yield that becomes aquifer recharge, <img src="https://render.githubusercontent.com/render/math?math=r_r\in [0,1]">
   * User will be required to make various adjustments as necessary specific to their project
      * E.g. elevation-based LAI adjustments when pixel changes from one landcover to another
1. :heavy_check_mark: [Regression of ET onto covariates](https://github.com/natedemaagd/LandCover/wiki/gls_spatial)
   * For each specified land cover, code will run regression of ET onto covariates
   * Code will automatically consider available types of spatial autocorrelation and choose the best fit based on AIC/BIC values
      * Test linear, Gaussian, ratio, spherical, and exponential errors
   * If sample is too large, must take subset of the data
      * It may be easiest for the user to take care of this. The function itself will return an error if there are too many data points for the amount of RAM the user has. Then, it can be left up to the user to make sure they provide a representative sample of data. Trying to automate this might cause issues in certain cases due to things beyond our control (size of data, choosing how a sample is decided, capabilities of users’ computers, etc.).
   * Output regression results
      * User will be responsible for converting it to a publishable regression table using a package like stargazer
1. :heavy_check_mark: [Prediction function](https://github.com/natedemaagd/LandCover/wiki/gls_spatial_predict)
   * Function that predicts the values of the dependent variable using the regression results above, for a given landcover.
   * User should use this to predict current expected values of the dependent variable, and also to predict again when the landcover changes. How this is done it outlined in the wiki page for the function `gls_spatial_predict`.
   * Option to output either a vector to add to a `data.frame` or a `raster`
1. :heavy_check_mark: [Plotting function](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot)
   * Function should take a raster and plot its values in ggplot, automatically formatted and polished.
   * Expand in future to allow for plotting not only values, but also priority categories (or make this its own plot function?)
   * :heavy_check_mark: Fix so that you have the option of graying out values of 0
   * :heavy_check_mark: Add [timelapse function](https://github.com/natedemaagd/LandCover/wiki/SimulationPlots) separately
1. :heavy_check_mark: [Invasion simulation](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread)
   * Create both snapshot and time series of invasion over a period of time specified by the user
      * Use Jonathan Page’s simulation code for time series
   * This section may be complicated behind the scenes with coding it, but should be pretty straight forward for the user. Only inputs will be the initial land cover raster, specifying land covers to spread, land covers that are susceptible to spread, and the annual spread rate
1. :no_entry: Water yield and recharge calculations
   * Automatically generate values, along with priority categories/breaks
      * Number of breaks can be determined by the user
   * It should be easy to automatically generate the line graphs, but other than that this should probably mostly output data.frames or rasters so the user can customize maps and figures to match their needs
      * Automating the scaling, etc. can be difficult, especially since it wouldn’t allow the user to customize things like legends
