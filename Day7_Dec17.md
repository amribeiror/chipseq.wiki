"Hello World" (part 2)

Between last entry and today's entry I realigned the control, sample1 and sample2 reads to the indexed genome version (NCBI's all_chr_ref_GRCh38.fa patch 11) that me and my colleagues agreed to use.

    Why using the same version and a single reference genome across all cell lines?

    Aligning the samples and control reads of the tested cell lines to the same reference genome reduces the variables that may potentially interfere with our findings. This allows us to compare our findings.

In addition, Illumina's adapters were removed,  the aligned .BAM files for the control and the two samples were converted to .SAM > .BED and used as input to MACS2 peak finder. MACS2 was run for samples 1 and 2 against control, in the two cases.

89407039 reads; of these:
89407039 (100.00%) were unpaired; of these:
6930763 (7.75%) aligned 0 times
60218807 (67.35%) aligned exactly 1 time
22257469 (24.89%) aligned >1 times
92.25% overall alignment rate
sample1_andre_bw2_aligned.txt (END)


MACS2 accepts several formats as input, one of them being .BAM. This indicates that there was no need to convert the .BAM files to .BED. However, one can visualise the alignments on UCSC Genome Browser which takes a .BED file as input; now that I had the .BED files, I  first generated a new output file with the aligned reads in a region of interest - I chose one region of the human genome already identified as a potential binding site for the ERbeta - and visualised on Genome Browser.