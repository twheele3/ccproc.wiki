#### What are attributes?
Attributes are additional details attached to data. In experimental terms, this can be thought of as the biological context that makes it interesting to compare different sets of cells, such as age, sex, genotype, treatment, and other nuances that you may wish to consider. In this page, I'll walk through how to use ccproc's attribute tagging system to add this information to your data for further analysis. 

#### Tagging attributes with Regex. 
With our data loaded into a ccdb table, you'll likely want some way to group your data based on which samples or experimental cohorts they came from. As the source image names are included from the Cell Counter metadata, the Image column may be a handy starting point to extract some experimental context. 
```r
head(ccdb$cells)
```
   -|.  .  .|                     Image|.  .  .
---:|------:|-------------------------:|------:
1   |.  .  .| TW21-26 IHC005 Dll4 5.czi|.  .  .
2   |.  .  .| TW21-26 IHC005 Dll4 5.czi|.  .  .
3   |.  .  .| TW21-26 IHC005 Dll4 5.czi|.  .  .
4   |.  .  .| TW28-19 IHC005 Dll4 1.czi|.  .  .
5   |.  .  .| TW28-19 IHC005 Dll4 1.czi|.  .  .
6   |.  .  .| TW28-19 IHC005 Dll4 1.czi|.  .  .

In the above data, I've included some info on which samples and experimental sets each image is taken from (such as TW21, and IHC005). It would be handy to extract my sample info from this string into a neatly factored column to cross-compare data between samples instead of images. This is where the `tag_attributes()` function comes in. This function lets you specify a [Regex rule](https://regexr.com/ "RegExr: Learn, Build, & Test RegEx") to extract some pattern from a string column into a new attribute column. For instance, below I've specified a rule to pull out a TW## pattern (my sample label) to a new Sample column:
```r
ccdb$tag_attribute( Regex     = "(TW[0-9]{2})", 
                    attribute = "Sample"      )

head(ccdb$cells)
```
   -|.  .  .|                     Image|.  .  .|Sample
---:|------:|-------------------------:|------:|-----:
1   |.  .  .| TW21-26 IHC005 Dll4 5.czi|.  .  .|  TW21
2   |.  .  .| TW21-26 IHC005 Dll4 5.czi|.  .  .|  TW21
3   |.  .  .| TW21-26 IHC005 Dll4 5.czi|.  .  .|  TW21
4   |.  .  .| TW28-19 IHC005 Dll4 1.czi|.  .  .|  TW28
5   |.  .  .| TW28-19 IHC005 Dll4 1.czi|.  .  .|  TW28
6   |.  .  .| TW28-19 IHC005 Dll4 1.czi|.  .  .|  TW28

This now lets me compare expression between my two samples using the new Sample column. By default, `source_col = "Image"`, but other source columns can be specified. Once the rule is in place, ccproc will attempt to apply it to any new cellcounter files you add.

#### Adding further attributes with a key
You will probably want to add additional experimental context to your data, such as sex, age, treatment, genotype, etc. Rather than just adding each one-at-a-time, you can load a key using `add_attributes_with_key()`. For this, I've created a CSV file with sample info, `SampleInfo.csv`:

Sample| Sex|Age (Days)|Genotype
-----:|---:|---------:|-------:
  TW21|   M|        61|Reg4-RFP;Lgr5-GFP
  TW28|   F|        58|Reg4-RFP

I then specify where to find the file with `keydb = "./SampleInfo.csv`, then that the function looks in the "Sample" attribute in the ccdb with `key_attribute = "Sample"`, and find the info in the file under the "Sample" column as well `key_column = "Sample"`. This then adds the info to the ccdb from all of the other columns.
```r
ccdb$add_attributes_with_key(keydb         = "./SampleInfo.csv",
                             key_attribute =           "Sample",
                             key_column    =           "Sample")

head(ccdb$cells)
```

   -|.  .  .|Sample| Sex|Age (Days)|Genotype
---:|------:|-----:|---:|---------:|-------:
1   |.  .  .|  TW21|   M|        61|Reg4-RFP;Lgr5-GFP
2   |.  .  .|  TW21|   M|        61|Reg4-RFP;Lgr5-GFP
3   |.  .  .|  TW21|   M|        61|Reg4-RFP;Lgr5-GFP
4   |.  .  .|  TW28|   F|        58|Reg4-RFP
5   |.  .  .|  TW28|   F|        58|Reg4-RFP
6   |.  .  .|  TW28|   F|        58|Reg4-RFP

Like with `tag_attributes`, this adds a rule to automatically parse any further files added to the ccdb. You may additionally add a `whichcells = ` argument, formatted as per the [which_cells](../wiki/which_cells) function to apply this rule only to specified subsets of cells. From here, you may wish to learn about using this function to [unblind images](../wiki/Blinding_And_Unblinding_Images_With_ccproc).  