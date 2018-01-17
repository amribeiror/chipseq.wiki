Today, the aligned .BAM files for the control and the two samples were converted to .SAM and then .BED and used as input to MACS2 peak finder. 

MACS2 was run for samples 1 and 2 against control, in the two cases.
To run MACS2 the command is the following:

#RUNS MACS2
#For sample1 against control
`macs2 callpeak -t /proj/sllstore2017067/project6/andre/datasets/sample1/sample1_andre_bw2_mapped.bam -c /proj/sllstore2017067/project6/andre/datasets/control/control_andre_bw2_mapped.bam -f BAM -n sample1 --outdir /proj/sllstore2017067/project6/andre/datasets/callpeaks`

#For sample2 against control
`macs2 callpeak -t /proj/sllstore2017067/project6/andre/datasets/sample2/sample2_andre_bw2_mapped.bam -c /proj/sllstore2017067/project6/andre/datasets/control/control_andre_bw2_mapped.bam -f BAM -n sample2 --outdir /proj/sllstore2017067/project6/andre/datasets/callpeaks`

MACS2 accepts several formats as input, one of them being .BAM. This indicates that there was no need to convert the .BAM files to .BED. However, one can visualise the alignments on UCSC Genome Browser which takes a .BED file as input; now that I had the .BED files, I first generated a new output file with the aligned reads in a region of interest - I chose one region of the human genome already identified as a potential binding site for the ERbeta - and visualised on Genome Browser. One can do that simply by loading our custom tracks (.BED file) on Genome Browser and press go.

![](https://tsugadiversifolia.files.wordpress.com/2018/01/untitled3-e1516155038154.png)

The figure depicts the regions of the DNA to where reads aligned. This regions in particular depicts the upstream region of gene GREB1 on chromosome 2; GREB1 gene is known to be a critical mediator of estrogen-stimulated proliferation of breast cancer cells. From top to bottom, the figure shows the two replicates for ERalpha in MCF-7 followed by control and the two replicates for ERbeta in MCF-7 followed by its respective control. One can also see some alternative spliced forms of the GREB1 gene product below. As peaks are located in regions upstream a particular gene, it is already a good indication that these may be binding sites to Estrogen Receptors located in the promotor regions of GREB1 but a comprehensive annotation of our peaks is desired. That will be done later on using HOMER.   