#### Information
tag_attribute is an in-place function for a ccdb object to create a new column extracting Regex information from an existing column in ccdb$cells.

#### Usage
`CellCounterDB$tag_attribute( Regex, attribute, source_col)`

#### Arguments
`Regex` String parseable as Regex

`attribute` String identifying output column in ccdb$cells

`source_col` String identifying source column in ccdb$cells

#### Example
```r
ccdb$tag_attribute( Regex = "(TW[0-9]{2})", 
                    attribute = "Sample", 
                    source_col = "Original.File")
```