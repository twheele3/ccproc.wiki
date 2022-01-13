#### Information
The CellCounterDB (ccdb) object is an R6 class object that contains a series of public functions that form the backbone of its utility.

A ccdb must be initialized with `CellCounterDB$new()`, using a CellCounter XML file or list of files.

#### Usage
```r
ccdb <- CellCounterDB$new( filelist, duplicate_radius)
```

#### Arguments

`filelist` A list or vector of strings containing directory and filename of CellCounter XML files to be parsed.

```duplicate_radius``` An integer value for pixels to specify a radius to merge duplicate cells.

#### Example
```r
ccdb <- CellCounterDB$new( filelist = list.files( "./ccfiles/" , full.names = TRUE ), duplicate_radius = 5 ) 
``` 