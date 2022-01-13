#### Information
aggregate_by_features extracts aggregated count and fractional data from the ccdb$cells dataframe based on specified parameters for statistical interpretation. Similar to aggregate_by_feature, this function bins results based on a combination of parameters.

#### Usage
`CellCounterDB$aggregate_by_feature( measure.by, group.by, whichcells, melt.data)`

#### Arguments
`measure.by` List of strings identifying boolean columns in ccdb$cells corresponding to markers of interest.

`group.by` Vector of strings identifying columns in ccdb$cells to separate counts by experimental grouping. Grouping should be in nested order of experimental grouping from broadest to most specific.

`whichcells` List of strings acting as a dictionary to create a data subset. See [CellCounterDB$whichcells](../wiki/CellCounterDB$which_cells) for formatting.

`melt.data` Boolean specifying whether to melt `measure.by` data to a generic format.

#### Output
`df` A dataframe of aggregated results based on arguments.

#### Example
```r
df <- ccdb$aggregate_by_features( measure.by = list("Marker1","Marker2"),
                                  group.by = c("Treatment","Sample","Crypt"), 
                                  whichcells = list("Experiment" = c("Experiment1")),
                                  melt.data = TRUE)
```