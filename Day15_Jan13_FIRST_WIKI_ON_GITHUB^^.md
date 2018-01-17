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

**update 3**
As an alternative approach to MACS, we would like to test HOMER to call the peaks in our samples and understand the differences in performance, if any. However, as one can read in HOMER's users manual in this page http://homer.ucsd.edu/homer/ngs/tagDir.html, HOMER does not accept .BAM files as input and therefore requires an extra step to convert .BAM files to tag directories when compared to MACS. We consider this a disadvantage of HOMER. For this reason, and given that MACS is indeed the most commonly used peak finder, we decided to skip this optional comparative analysis.

We are now at an advanced phase of the poster preparation.
A group meeting will be held tomorrow to take the last decisions as a group.
Our group member Rajitha described us the SeqMiner tool and what we can take from it. SeqMiner is a web-based tool that, among other things, can generate a heatmap with the distribution of reads around chosen genomic regions (as shown in our poster). This is not only a powerful tool for ChIP-seq data interpretation but also a good benchmark of antibody specificity in a ChIP-seq experiment.