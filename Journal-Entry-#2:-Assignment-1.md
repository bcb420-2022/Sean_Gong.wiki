## Objective
* Follow the instruction of A1.
  * Choose a RNA-seq Data set.
  * Filter the data.
  * Map the data to HUGO gene symbols.
  * Normalize the data. 

## Process
* Choosing a data set.
  * Similar process with slides were used to select my dataset.
  * By using the GEOmetadb (GEO database) R package, I made an SQL query to look for an RNA seq dataset regarding human cancer that was submitted after the date 2015-01-01. 
  * I chose the GSE164531 data set which is linked to a study on identification of NEDD9 regulated genes in VCaP prosatate cancer cells.
* Filtering data
  * Filtered out low counts from the data set. The threshold was set to 3 as the edgeR recommends the threshold to be the number of replications in our dataset.
* Mapping the Data.
  * Mapping was successful using biomarT R package with grch38.p13 , but there were 1012 missing identifiers.
  * I decided to map them to gene names instead of symbols.
    * I really don't know what to do with these missing symbols, but I do have a record of which ones are missing, so I could possibly chuck these out later on / try other solutions. But for now, I thought using gene names was a sufficient solution to the problem.
* Normalizing the data.
  * Used the TMM method outlined in lecture notes.
  * Pre-normalization vs post-normalization does not seem to differ in a significant way by checking the density plots and box plots.

## Conclusion
The assignment seemed to be straightforward, all processes ran with no issues except the missing identifiers. I decided to keep the missing identifiers as is for now and remove/deal with them later during analysis.