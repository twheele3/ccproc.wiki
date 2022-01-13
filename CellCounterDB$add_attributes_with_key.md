#### Information
Adds attribute to ccdb$cells dataframe based on a key. May be used to unblind images with a blinding key, or add experimental details for further processing. Functions in-place.

#### Usage
`CellCounterDB$add_attributes_with_key( key_attribute, keydb, key_column)`

#### Arguments
`key_attribute` String identifying the ccdb$cells column to compare against key_column.

`keydb` String identifying a CSV file to use as a key.

`key_column` String identifying the keydb column to compare against key_attribute.

#### Examples
```r
CellCounterDB$add_attributes_with_key( key_attribute = "Image",
                                       keydb = "./BlindingKey.csv",
                                       key_column = "key" )
```

```r
CellCounterDB$add_attributes_with_key( key_attribute = "Sample",
                                       keydb = "./TreatmentKey.csv",
                                       key_column = "Sample" )
```
