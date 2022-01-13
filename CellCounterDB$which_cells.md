#### Information 
CellCounterDB$which_cells calls the rows of cells in ccdb$cells that fit within criteria specified in a list formatted to reference list entry names to a vector of criteria (similar to a dictionary).

This function must be called on a processed ccdb object.

#### Usage
```CellCounterDB$which_cells( listconditions )```

#### Arguments
`listconditions` List of vectors, strings, booleans, or numbers formatted with a String reference per entry that reference inclusive criteria.

#### Output
`v` Vector of row numbers matching criteria.

#### Examples
```r 
v <- ccdb$which_cells( listconditions = list( "Experiment" = "Experiment1",
                                              "Marker1" = TRUE)
# Returns all rows for cells from Experiment1 that were positive for Marker1.
```

```r 
v <- ccdb$which_cells( listconditions = list( "Experiment" = c("Experiment1","Experiment2"),
                                              "Marker1" = c(TRUE,FALSE),
                                              "Position.Crypt.Abs" = 0:20)
# Returns all rows for cells in either Experiment1 or Experiment2, 
# in which Marker1 was TRUE or FALSE (ie not NA, or not measured), 
# and only from cells that are in crypt positions 0 to 20. 
```