## This is me creating and committing a wiki page to github directly from the command line ^^

**update 2**

I continue ultimating details for the poster presentation in two days.
With the following commands, I generated a proper Pearson's correlation graph showing the correlation between replicates for the different experimental conditions; we decided not to exclude outliers nor include a title for each graph:

```
module add bioinfo-tools
module add deepTools

plotCorrelation -in correlation_andre.npz -p scatterplot -c pearson -l replicate_1 replicate_2 -o scatterplot_andre_labelled.png
plotCorrelation -in correlation_javi.npz -p scatterplot -c pearson -l replicate_1 replicate_2 -o scatterplot_javi_labelled.png
plotCorrelation -in correlation_rajitha.npz -p scatterplot -c pearson -l replicate_1 replicate_2 -o scatterplot_rajitha_labelled.png
```
