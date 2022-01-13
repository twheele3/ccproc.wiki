#### Information
`blind_files` is a function to automatically blind filenames to reduce bias in analysis. Blinded filenames will be comprised of a title header bound with a clock integer of when the blinding occurred. Blinded filenames may be unblinded in a ccdb using [CellCounterDB$add_attributes_with_key](./wiki/CellCounterDB$add_attributes_with_key) or to a dataframe with add_columns_with_key (pending doc).

#### Usage
`blind_files( source_dir, output_dir, key_dir, title_header, overwrite_filenames)`

#### Arguments
`source_dir` String specifying the source directory for files to be blinded. All files within the directory will be blinded.

`output_dir` String specifying the output directory for blinded files. Default of NA will output in source_dir.

`key_dir` String specifying the directory to save a csv for the blinding key. Default of NA will output in source_dir.

`title_header` String specifying information to include in blinded filenames, such as stains used.

`overwrite_filenames` Boolean specifying whether to overwrite filenames in-place. Default FALSE.

#### Example
```r
blind_files( source_dir          = "./Images/Stain1/",
             output_dir          = "./Images/Blinded/",
             key_dir             = "./Blinding_keys/",
             title_header        = "Stain1",
             overwrite_filenames = FALSE) 
```