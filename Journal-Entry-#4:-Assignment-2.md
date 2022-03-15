## Objective
* Follow the instruction of A2.
  * Run differential gene expression analysis on normalized dataset obtained from A1.
  * Run thresholded over-representation analysis.
## Process
* Run differential gene expression analysis on normalized dataset obtained from A1.
  * Revisited removing duplicate genes as I have made a mistake in A1 and now correctly removed duplicate genes.
  * Plotted MDS plot as I have not included the plot in A1 and it is needed to determine which factors to choose for my model.
  * Calculate P-vlaue using the Limma Method.
    * I decided to give the Limma method for comparison with the EdgeR Quasi Liklihood Method and for practice purposes.
  * Calculate P-value using Quasi Liklihood Method.
    * I used the results from this method instead of Limma as even Limma suggests users to use the EdgeR Quasi Liklihood Method instead of Limma.
  * Plotted volcano plot of differentially expressed genes.
  * Plotted Heatmap of top hits.

* Run thresholded Over-Representation Analysis
  * Created thresholded lists for significantly up-regulated genes, significantly down-regulated genes and all significantly differentiated genes (basically a combined list of the up-regulated and down-regulated gene list).
  * Ran g:Profiler on all of the 3 thresholded lists seperatly.
    * Results aligned with the some of the conclusions of the original paper which was very cool to see.
    * Found several papers that discuss mechanisms/conclusions that relate to the over-representation analysis results.

## Improvements from A1 (Thanks for the feedback!)
* Found out about table of contents and citations in R markdown which I implemented for A2 as I have not included them in A1.
* Included figure/table captions for better understanding of the figures.
* Tried to include more details in discussion.

## Conclusion
Personally, A2 was much more interesting than A1 mainly because I got to do more analysis in A2. A1 was pretty straightforward as it covered mostly initial data exploration, filtering and normalization which are very important steps but not the most exciting. However, in A2 I got to run some analysis on the data and find some interesting results that align with the papers I have read for my dataset. Overall, I think I have improved on my report writing skills (thanks to the feedback on A1) and feel a bit more confident running differential expression analysis and over-representation analysis on RNA-seq datasets!