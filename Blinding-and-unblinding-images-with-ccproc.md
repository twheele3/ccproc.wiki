#### Blinding images for annotation
When conducting an experiment, it may help reduce bias to blind your data. This can occur at several points, from blinding slides when preparing to image, to blinding images themselves to remove clustering bias (such as wanting to see a pattern emerge in images from slide "A" vs slide "B"). To this end I've added some simple blinding tools to ccproc to help with making this task more simple. 

The `blind_files()` function is a standalone function that looks into a source directory and creates blinded versions of each, along with a key file. By default, this function will name files by a tag combined with a timestamp (to render it unique) and a randomized number. For instance, a blinded filename may look like `"BLIND-1576091079-13.png"`. This function also lets you set a title header to give experimental context (default `title_header = "BLIND"`), an output folder (default `output_dir = NA`), or lets you overwrite names in-place if your original images are disposable (default `overwrite_names = FALSE`).

Let's say that I have a set of Lrig1-stained images, and want to know which protein pattern to watch out for when annotating. I can blind these images for scoring as such:
```r
blind_files( source_dir = "./Lrig1 Images",
             output_dir = "./Images for scoring",
             title_header = "Lrig1")
"Files in "./Lrig1 Images" have been blinded to Lrig1-1576092544-## in "./Images for scoring"."
"Blinding key path: "./Images for scoring/Lrig1-1576092544 Blinding Key.csv""
```
Note that the confirmation message also outputs the path for the blinding key, `"./Images for scoring/Lrig1-1576092544 Blinding Key.csv"`. Copy this to a convenient location, as this will be used later to unblind the images after [annotating them](../wiki/Image-Annotation-With-Cell-Counter) and [loading them into a ccdb](../wiki/Processing-CellCounter-Annotations-with-ccproc).
```r
head(ccdb$cells)
```

   -|.  .  .|                  Image|.  .  .
---:|------:|----------------------:|------:
1   |.  .  .| Lrig1-1576092544-1.czi|.  .  .
2   |.  .  .| Lrig1-1576092544-1.czi|.  .  .
3   |.  .  .| Lrig1-1576092544-2.czi|.  .  .
4   |.  .  .| Lrig1-1576092544-2.czi|.  .  .
5   |.  .  .| Lrig1-1576092544-3.czi|.  .  .
6   |.  .  .| Lrig1-1576092544-3.czi|.  .  .

#### Unblinding blinded images. 

Once you have your files loaded into ccproc, you'll naturally want to unblind them for analysis. This can be done with the function `ccdb$add_attributes_with_key()`.

I then specify where to find the key with `keydb = "./Images for scoring/Lrig1-1576092544 Blinding Key.csv"`, then that the function looks in the "Image" attribute in the ccdb with `key_attribute = "Image"`, and find the info in the file under the "key" column as well `key_column = "key"`. This then adds the info to the ccdb from the "Original File" column.
```r
ccdb$add_attributes_with_key(keydb         = "./Images for scoring/Lrig1-1576092544 Blinding Key.csv",
                             key_attribute =                                                  "Image",
                             key_column    =                                                    "key")

head(ccdb$cells)
```
   -|.  .  .|                  Image|.  .  .|Original File
---:|------:|----------------------:|------:|-----:
1   |.  .  .| Lrig1-1576092544-1.czi|.  .  .|TW33-2 IHC010 Lrig1 1.czi
2   |.  .  .| Lrig1-1576092544-1.czi|.  .  .|TW33-2 IHC010 Lrig1 1.czi
3   |.  .  .| Lrig1-1576092544-2.czi|.  .  .|TW31-2 IHC010 Lrig1 4.czi
4   |.  .  .| Lrig1-1576092544-2.czi|.  .  .|TW31-2 IHC010 Lrig1 4.czi
5   |.  .  .| Lrig1-1576092544-3.czi|.  .  .|TW32-3 IHC010 Lrig1 2.czi
6   |.  .  .| Lrig1-1576092544-3.czi|.  .  .|TW32-3 IHC010 Lrig1 2.czi

These Original File values can then be [tagged with further experimental context](../wiki/Adding-Experimental-Context-With-Attributes) as appropriate. 