#### Finding subsets within your data
Once a substantial ccdb is accumulated, you'll likely want to pull subsets of data to start answering specific questions. CryptCount provides a tool for getting specific cells of interest based on specific parameters. Essentially, it is a search tool to look through for data matching specific criteria. The CryptCount method is list-based, allowing you to search for many different criteria at once, in the form of the `ccdb$which_cells(conditions)` command. A generic function is also available to search any dataframe or table with named columns, `which_rows(df,conditions)`

First, let's say that I'm interested in looking at how many Reg4-marked cells are present at or below position 10 in crypts. I'll create a list of search conditions, specifying column (or attribute) names, and a list of inclusive conditions to search for.
```r
search_conditions <- list( "Reg4"               =   TRUE,
                           "Position.Crypt.Abs" =   0:10) 
```
In this list, I created a vector from 0:10 for Absolute Crypt Positions because these are all of the cell positions I'm interested in. If I wanted to search for all cells that were stained for Reg4, regardless of outcome, I could pass an argument of `"Reg4" = c(TRUE, FALSE)` as the two possible outcomes for any slide so stained. If I wanted to exclude Reg4 results, I could pass an argument of `"Reg4" = NA`, as images not indicated for specific markers default to this value.

Next, I'll pass the `search_conditions` over to `which_cells()`:
```r
indices <- ccdb$which_cells( search_conditions )
head(ccdb$cells[indices,]) 
```
   -|.  .  .|Crypt|Position.Crypt.Abs|Reg4
---:|------:|----:|-----------------:|---:
1   |.  .  .|   35|                 3|TRUE
2   |.  .  .|   35|                 5|TRUE
3   |.  .  .|   37|                 2|TRUE
4   |.  .  .|   37|                 4|TRUE
5   |.  .  .|   37|                 7|TRUE
6   |.  .  .|   63|                 3|TRUE

The value returned is a set of indices indicating the rows of interest. These can be applied to the ccdb$cells table to get to the data.