I started with a quick data analysis using FastQC (`module add FastQC`).

Here are some of the results:

Control:

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled31-e1512333768463.png)

Sample1 (summary):

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled32-e1512333902218.png)

Sample2 (summary):

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled33-e1512334148450.png)

I'll revisit these statistics later on in the project as I want to start with the alignment now.

**edit:** FastQC provides useful stats for nerds like me, namely how many reads there are for the control, sample1 and sample2 (96 694 548 reads in the control, 89 407 039 reads in sample1 and 89 426 482 reads for sample2) for MCF-7 ERbeta experiments. Compared with the other experiments (ERalpha in MCF-7 and ERbeta in SW-480/620), MCF-7 ERbeta has a higher sequencing depth given that the main goal is to actually discover novel binding motifs for ERbeta while those for Eralpha are already known from previous studies.
Reads are single end and have a sequence length of 50 bp and a GC content of 43% (44% for sample2). Overall, the quality of this data is good, having passed in 8 out of 12 tests with no sequences flagged as poor quality. Two of the failed tests refer to the per sequence GC content and overrepresented sequences (see figures below) both of which are due to the presence of Illumina's sequencing adapters. 

![](https://tsugadiversifolia.files.wordpress.com/2018/01/untitled-e1516121399822.png)
![](https://tsugadiversifolia.files.wordpress.com/2018/01/untitled1-e1516121692714.png)

Illumina's TruSeq indexed adapters are required for the sequencing to work as their sequence is known and is used to sequence the (unknown) DNA sequence of interest, flanking the DNA fragments in the PCR amplification step. However, as the fragmentation of DNA by sonication generates fragments of randomized length, some of these fragments become too short for the reading length defined on the Illumina sequencing platform (50 bp, in our case) which explains why are Illumina's adapters sequenced in 3.60% (in control), 3.41% (in sample1) and 5.81% (in sample2) of our reads. With this in mind, and knowing that these adapters are designed to NOT HAVE any complementarity to any region of the human genome, they will not align nor interfere with the alignment. The loss of information - the actual DNA of interest - is also residual, estimated to be a dozen of bp on the affected reads only and compensated by a fairly good sequencing depth.
Nevertheless, we did remove these adapters and, as one can see in the figure below, there were no gains in data quality, on the contrary; when only the adapter sequences are removed, we obtain reads that are down to 20-bp long and fail on the per base sequence content test and worsen on the sequence length distribution. For these reasons, in the replicates in the MCF-7 cell line treated with ERbeta the adapters were not removed.

![](https://tsugadiversifolia.files.wordpress.com/2018/01/untitled2-e1516121879526.png)

**update 2**

Ahoy! ^^ (started STAR run)

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled2-e1512339280617.png)

**update 3**

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled4-e1512340018610.png)

Is... STAR this fast?! This was the mapping of control reads. Will now proceed to samples 1 and 2.

**update 4**

Control, sample1 and sample2 reads are now mapped to Ensembl's human reference genome GRCh38 Release 90. The mapping was surprisingly much faster than I anticipated and I will do now the indexing using the same reference genome but using bowtie2 to see how the two aligners compare. Some articles refer STAR is more suitable to map RNA-seq reads but can still be used to map DNA sequencing reads IF three options are set referring to the exonic/intronic regions; I run STAR with the default parameters. Bowtie2 should therefore perform better for DNA reads.

STAR mapped reads generated a .sam file which I can then convert to .bam file and load on Genome Browser to visualize the alignment.