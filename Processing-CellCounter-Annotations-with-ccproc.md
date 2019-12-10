### Introduction to ccproc processing
ccproc is intended to process XML files generated with Cell Counter. The basic workflow of processing is:
Load Files -> 

#### Loading files into ccproc
First, a list of filenames to load must be passed to a new CellCounterDB object as it's initialized. In my case, I've created a directory exclusively for cellcounter data files, so use `list.files()` on that directory with `full.names = TRUE`. 
```r
ccdb <- CellCounterDB$new( list.files( path = "./data", full.names = TRUE) ) 
```
Data can be accessed by calling the ccdb object's 'cells' table. A column is present for each marker, as well as other file-specific details. Data from XML files are stored in list format in the `ccdb` object under the Image filename that they were derived from (`ccdb$CCFiles[[img.name.here]]`)
```r
head(ccdb$cells)
```
   -|       X|       Y|   Z|                     Image|Index| Dll4|Lgr5-EGFP|Reg4-dsRed
---:|-------:|-------:|---:|-------------------------:|----:|----:|--------:|---------:
1   |23.10966|189.4384|  11| TW21-26 IHC005 Dll4 5.czi|    1| TRUE|    FALSE|     FALSE
2   |32.84004|190.3506|  11| TW21-26 IHC005 Dll4 5.czi|    2|FALSE|    FALSE|     FALSE
3   |37.09708|183.9651|  11| TW21-26 IHC005 Dll4 5.czi|    3| TRUE|    FALSE|      TRUE
4   |41.65820|179.0999|  11| TW21-26 IHC005 Dll4 5.czi|    4|FALSE|    FALSE|     FALSE
5   |43.48265|172.7143|  11| TW21-26 IHC005 Dll4 5.czi|    5| TRUE|    FALSE|      TRUE
6   |43.78672|166.6328|  11| TW21-26 IHC005 Dll4 5.czi|    6|FALSE|    FALSE|      TRUE

#### Removing duplicates
Once the ccdb object is initialized, processing can begin. Before processing, it may be useful to try to remove duplicates that could have occurred due to accidental double-clicking. This will remove them in a specified pixel radius `r`, relative to the original image scale. Keep in mind that images are often several times larger than the scale needed for full view on a standard 1080p monitor.

```r
ccdb$remove_duplicates(r=10)
"No duplicate cells detected in 10 pixel radius."
```

#### Processing features
After data is loaded and cleaned up, it can be processed into features (multicellular structures of interest). The default feature is a crypt (as a cross-section from base to lumen). See Advanced Feature Processing for more options (link pending). 

```r
ccdb$processFeatures()
```
Looking at `head(ccdb$cells)` shows that there are now columns for the feature type and positions relative to origins in features. 

   -|.  .  .|Crypt|Position.Crypt
---:|------:|----:|-------------:
1   |.  .  .|    3|             1
2   |.  .  .|    3|             0
3   |.  .  .|    3|            -1
4   |.  .  .|    3|            -2
5   |.  .  .|    3|            -3
6   |.  .  .|    3|            -4

Crypts are identified by unique numbers between all processed images. If needed, crypt info can be accessed by calling `ccdb$crypts[[#]]`. Also note that Position.Crypt can be negative. This is because positions are treated as a vector relative to the origin. To parse this as an absolute position, a new column can be created for ease of access (optional).
```r
ccdb$cells$Position.Crypt.Abs <- abs(ccdb$cells$Position.Crypt)
```

#### Verifying results with debug plots
Finally, to ensure that your files processed the way you expect, you may wish to verify that everything is in order. The easiest way of doing this is just by looking at the vectorization results. ccproc includes a debug plot tool which produces a simple image that shows which cells are connected to which after processing. Each cell has the position relative to origin in feature (upper) and index number in image (lower). Additional options are available to help debug troublesome files (link pending).

```r
ccdb$plot_debug( images  = names(ccdb$CCFiles),
                 savedir = "./debug_images" )
```
[[https://github.com/twheele3/ccproc/blob/master/img/ccproc_processing/debug_plot_ex.png|alt=debugplot]]
