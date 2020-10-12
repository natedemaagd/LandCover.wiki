Welcome to the LandCover wiki! Here, I store all of the documentation and examples for the functions in this package. An `R` markdown file that acts as a tutorial provides a fully-executable version of all the examples in this wiki is available [here](R/LandCover-example.Rmd). Since this package is still a work in progress, the [Project Outline](https://github.com/natedemaagd/LandCover/wiki/Project-Outline) page shows what's been done and what's coming up next.

## Function documentation
These functions are listed in the suggested order for your workflow. The examples in the pages mirror those in the [tutorial](R/LandCover-example.Rmd).
1. [`rasters_to_dataframe`](https://github.com/natedemaagd/LandCover/wiki/rasters_to_dataframe) Convert `raster`s into a single `data.frame`.
1. [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial) Run a spatial GLS model that chooses the best correlation structure based on model AIC.
1. [`gls_spatial_predict`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial_predict) Predict values using results from [`gls_spatial`](https://github.com/natedemaagd/LandCover/wiki/gls_spatial) for a specified landcover.
1. [`LandCoverPlot`](https://github.com/natedemaagd/LandCover/wiki/LandCoverPlot) Plot categorical, continuous, and priority plots. This function can be called at various points throughout the workflow, depending on what plots are needed.
1. [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread) Run a simulation of landcover spread and associated changes to the dependent variable.
1. [`unit_converter`](https://github.com/natedemaagd/LandCover/wiki/unit_converter) Converts all dependent variable raster values according to a specified value using results from [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread).
1. [`SimulationPlots`](https://github.com/natedemaagd/LandCover/wiki/SimulationPlots) Plot figures associated with the [`LandCoverSpread`](https://github.com/natedemaagd/LandCover/wiki/LandCoverSpread) function.
