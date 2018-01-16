I started with a quick data analysis using FastQC (`module add FastQC`).

Here are some of the results:

Control:

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled31-e1512333768463.png)

Sample1 (summary):

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled32-e1512333902218.png)

Sample2 (summary):

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled33-e1512334148450.png)

I'll revisit these statistics later on in the project as I want to start with the mapping now.

###Q: What are the overrepresented sequences and why are they important?

Overrepresented sequences are present in the two samples and control and corresponds to Illumina's TruSeq indexed adapters used to flank the DNA fragment in the PCR amplification step.

**update 2**

Ahoy! ^^ (started STAR run)

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled2-e1512339280617.png)

**update 3**

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled4-e1512340018610.png)

Is... STAR this fast?! This was the mapping of control reads. Will now proceed to samples 1 and 2 and I should do a recap and describe each sample/step in detail in a log entry very soon.

**update 4**

Control, sample1 and sample2 reads are now mapped to Ensembl's human reference genome GRCh38 Release 90. The mapping was surprisingly much faster than I anticipated and I will do now the indexing using the same reference genome but using bowtie2 to see how the two mappers compare. Some articles refer STAR is more suitable to map RNA-seq reads but can still be used to map DNA sequencing reads IF three options are set referring to the exonic/intronic regions; I run STAR with the default parameters. Bowtie2 should therefore perform better for DNA reads.

STAR mapped reads generated a .sam file which I can then convert to .bam file and load on Genome Browser to visualize the alignment.