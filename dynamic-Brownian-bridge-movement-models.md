In this workflow, one step is fitting **dynamic Brownian bridge movement models** (dBBMM) for our wildlife movement data, which creates **utilization distributions** (UD) for individual animals' movement across the landscape.


- This model calculates the utilization distribution of a track, using location, time, and error per fix with a moving window to determine where the animal likely changed behavior
  - Behavioral change point analysis
  - Admittedly biased, not the best metric which is why the code isn’t updated well by the developers
- We run a model for animal movement tracks for each individual separately in 2019 and 2020
   - each model process is independent
- Executed with function [brownian.bridge.dyn](https://www.rdocumentation.org/packages/move/versions/4.2.5/topics/brownian.bridge.dyn)
  - Only in `move` package, not in `move2`
- Accepts `move` or `movestack` spatial objects
  - `sp` objects, not `sf` objects
  - `sp` is older than `sf`; is not as compatible with the `tidyverse` and rest of the geospatial world compared to `sf`
- Prior to running model, need to:
  - Load in event dataframe from database
  - Create `move` object with CRS of input data defined with proj string
  - Define the variance for the model with [brownian.motion.variance.dyn](https://www.rdocumentation.org/packages/move/versions/4.2.5/topics/brownian.motion.variance.dyn)
  - Transform the CRS of the move object to an equal area or equidistant CRS
    - Paper suggests to use equal area CRS
    - Function documentation specifies requirement to use [move::spTransform] (https://www.rdocumentation.org/packages/move/versions/4.2.5/topics/spTransform) prior to modeling, which defaults to transforming the data to Azimuthal Equidistant CRS but can be set to transform to other CRS such as Mollweide equal distance
    - Default destination CRS of spTransform is an equidistant CRS
    - optionally, we can [Burst the track](https://cran.r-project.org/web/packages/move/vignettes/move.html#bursting-a-track) - this assigns a categorical variable to each event and this is flexible, for example it could be whether the event occurred at night or day. In our case, this results in each layer of the resulting dBBMM having one UD for each week of data because we assign the week number for that year in our database. So the entire stack is for one individual for one year, and the number of layers is equivalent to the number of weeks within that year that has at least the min number of events for that individual
- Model parameters
  - Window size
  - Margin
  - Error (variance)
  - raster
    - If a raster is provided then
`brownian.bridge.dyn` calculates the UD based on that. If a numeric value is provided it is interpreted as the resolution of the raster cells (in map units, meters for our case). The default is value of 1, which is what we use.
- Output: spatial object of class `DBBMMBurstStack`
  - Contours of animal movement, one layer = 1 week of data
  - Can be converted into a raster and mapped
  - all the summed values of the raster should equal 1
- Reading in the `DBBMMBurstStack` reveals that with the equidistant CRS, the CRS can not be recognized by GDAL.

```
Warning: PROJ: proj_as_proj_string: Unsupported conversion method: Azimuthal Equidistant (GDAL error 1)
```
- Reading in the `DBBMMBurstStack` reveals that with the equal area CRS, the CRS can be recognized


**Proposed Improvements** 

- Be mindful of variance value
  - this is in the units of the CRS
  - we have these values static for all species and tags, but we could make this custom in the future if there is a good incentive to
- Make UD output maps
- Thorough testing for ideal window size and margin value selection
  - potentially make window size and margin custom per species, but would have to justify each which requires specialist knowledge
- Consider using a different default raster value
