### Introduction to ccproc processing
ccproc is intended to process XML files generated with Cell Counter. The basic workflow of processing is:
Load Files -> 

##### Loading files into ccproc
First, a vector of filenames is constructed to input later. In my case, I've created a directory exclusively for cellcounter data files. When initializing a CellCounterDB object, a list of filenames is expected.

```r
ccdb <- CellCounterDB$new( list.files("./data", full.names = TRUE) ) 
```

##### Removing duplicates
Once the ccdb object is initialized, processing can begin. Before processing, it may be useful to try to remove duplicates that could have occurred due to accidental double-clicking. This will remove them in a specified pixel radius **r**, relative to the original image scale.

```r
ccdb$remove_duplicates(r=5)
```

##### Processing features
After data is loaded and cleaned up, it can be processed into features (multicellular structures of interest). The default feature is a crypt (as a cross-section from base to lumen). See Advanced Feature Processing for more options (link pending).

```r
ccdb$processFeatures()
```

##### Verifying results with debug plots
Finally, to ensure that your files processed the way you expect, you may wish to verify that everything is in order. The easiest way of doing this is just by looking at the vectorization results. ccproc includes a debug plot tool which produces a simple image that shows which cells are connected to which after processing. Additional options are available to help debug troublesome files (link pending).

```r
ccdb$plot_debug( images  = names(ccdb$CCFiles),
                 savedir = "./debug_images" )
```
```
[[https://github.com/twheele3/ccproc/blob/master/img/ccproc_processing/debug_plot_ex.png|alt=debugplot]]
