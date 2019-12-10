### Introduction to ccproc processing
ccproc is intended to process XML files generated with Cell Counter. The basic workflow of processing is:
Load Files -> 

###### Loading files into ccproc
First, a vector of filenames is constructed to input later. In my case, I've created a directory exclusively for cellcounter data files. When initializing a CellCounterDB object, a list of filenames is expected to initialize with.

```r
ccdb <- CellCounterDB$new( list.files("./data", full.names = TRUE) ) 
```

###### Removing duplicates
Once the ccdb object is initialized, processing can begin. Before processing, it may be useful to try to remove duplicates that could have occurred due to accidental double-clicking. This will remove them in a specified pixel radius relative to the original image.
