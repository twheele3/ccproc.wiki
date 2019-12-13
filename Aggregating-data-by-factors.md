Once you have data loaded and processed into a ccdb, and attributes factored in, you'll likely want to actually measure occurrences relative to some of these factors. `ccproc` has built-in tools available that utilize R's table tools to quickly and flexibly extract and parse data of interest.

Firstly, let's say that I want to find out how many Reg4+ cells there are per sample per crypt using the function `ccdb$aggregate_by_factor()`, which will output a dataframe. This is a nested analysis that looks first within samples, then crypts. That is, crypts are subsets of samples, but not the other way around. This is important for formatting our arguments. I'm going to specify these two variables to `group.by`, and a single marker column to `measure.by`. Note that `measure.by` columns are expected to be boolean values (`TRUE` or `FALSE`). NA values are automatically excluded (meaning only cells that were stained for are counted).

```r
aggregate.df <- ccdb$aggregate_by_factor( group.by   = c("Sample","Crypt"),
                                          measure.by =              "Reg4")
head(aggregate.df)
```

   -|Sample|Crypt|MarkerCombo|Marker1|Count|Ratio
---:|-----:|----:|----------:|------:|----:|----:
1   |  TW21|   26|        0.1|   Reg4|   36|0.90000000
2   |  TW21|   27|        0.1|   Reg4|   40|0.86956522
3   |  TW21|   28|        0.1|   Reg4|   46|0.90196078
4   |  TW28|   53|        0.1|   Reg4|   36|0.85714286
5   |  TW28|   54|        0.1|   Reg4|   38|0.90476190
6   |  TW28|   55|        0.1|   Reg4|   46|0.88461538

First, notice that the `group.by` factors are shown on the left. Next, the `MarkerCombo` column's value of `0.1` is not a number, but an indicator for `0` expression of `Marker1` (in the next column). The reason for this format is explained more below in a multi-factor comparison. Finally, counts per expression combo per grouping factors is given, as well as the ratio of those counts compared to other possible combos of measured markers. This allows you to quickly compare raw counts as well as relative counts compared to all other possible outcomes. So in summary, in this output we're looking at counts of cells that are not expressing Reg4 in Reg4-stained crypts, which have an average of about 41 per crypt, making up about 90% of all such cells. If I want to look at positive events, I can specify the subset as such:

```r 
reg4.df <- aggregate.df[which(aggregate.df$MarkerCombo == "1.1"),]
head(reg4.df)
```

   -|Sample|Crypt|MarkerCombo|Marker1|Count|Ratio
---:|-----:|----:|----------:|------:|----:|----:
1   |  TW21|   26|        1.1|   Reg4|   4|0.10000000
2   |  TW21|   27|        1.1|   Reg4|   6|0.13043478
3   |  TW21|   28|        1.1|   Reg4|   5|0.09803922
4   |  TW28|   53|        1.1|   Reg4|   6|0.14285714
5   |  TW28|   54|        1.1|   Reg4|   4|0.09523810
6   |  TW28|   55|        1.1|   Reg4|   6|0.11538462

Now we can see the other side of it, that there are about 5 Reg4+ cells per crypt, making up about 11% of the total crypt. 

Now that we've measured a single simple factor, let's look at the logic of the MarkerCombo column as we measure by multiple factors at once. Let's say that I want to determine the co-positivity of a Reg4-RFP reporter line as validation. I can draw out the data as such:
```r
aggregate.df <- ccdb$aggregate_by_factor( group.by   =  c("Sample","Crypt"),
                                          measure.by = c("Reg4","Reg4-RFP"))
print(aggregate.df[which(aggregate.df$Crypt==26),])
```

   -|Sample|Crypt|MarkerCombo|Marker1| Marker2|Count|Ratio
---:|-----:|----:|----------:|------:|-------:|----:|----:
1   |  TW21|   26|    0.1:0.2|   Reg4|Reg4-RFP|   32|0.8
51  |  TW21|   26|    1.1:0.2|   Reg4|Reg4-RFP|    0|0.0
101 |  TW21|   26|    0.1:1.2|   Reg4|Reg4-RFP|    4|0.1
151 |  TW21|   26|    1.1:1.2|   Reg4|Reg4-RFP|    4|0.1

Using crypt 26 as an example crypt, this tells me that there are 0 Reg4+ cells that aren't reporting, with 4 cells co-expressing with the reporter and another 4 reporting that don't have Reg4 expression, about 10% on each of those. 