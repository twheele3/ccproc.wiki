#### Information
plot_debug is a ccdb object function to create debug images of processed files for visual inspection to verify results. This should be conducted on every file at least once to verify that the processing algorithm parsed the file to a satisfactory degree. Output images show all connected cells, which should display as readily identifiable crypts. Any separate clusters of cells or unseparated crypts should be immediately recognizable. 

#### Usage
`ccdb$plot_debug( images, savedir, full_algo_debug)`

#### Arguments
`images` Vector of strings specifying CCFiles by image name to run the function on. 

`savedir` String specifying the output folder for generated images.

`full_algo_debug` Boolean specifying whether to include visual information showing which step each connection passed. May allow for better correction of errors and understanding of algorithm function. 

#### Example
```r 
ccdb$plot_debug( images = names(ccdb$CCFiles),
                 savedir = "./debug/",
                 full_algo_debug = FALSE)
```