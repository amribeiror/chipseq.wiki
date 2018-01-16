One thing I noted while working with STAR and Bowtie2 at the same time is that Bowtie2 indeed requires much more computing time (hours) than STAR (minutes), both for the indexing and the alignment of reads. It is also harder to know when jobs are completed when using Bowtie2 as quite a large amount of time can go by without any modification on the generated files or new results on the log file. 

**edit:** it is not hard to know when jobs are completed or get an error; the command `jobinfo -u arosa` gives a list of all jobs that are running and on the queue and the generated .logs contain any error message. 

At the moment, I'm not sure if this is merely due to the characteristics of the algorithms themselves or to the characteristics of my data. I'm using the Rackham cluster (via sbatch) to run all the commands, with 12 CPUs.

**edit:** the higher the number of CPUs I request with sbatch, the longer a job will be on the queue. I think this might be related to the need to have the 12 CPUs available (?). Anyway, I readjusted the number of requested CPUs in later commands. 

Anyway, because running commands using STAR is much faster, I can quickly identify and solve minor problems that I'm facing along the way and optimize the commands to then apply on Bowtie2 aligned data.

The commands that I used to index the reference genome and align the control reads with Bowtie2 were:

`bowtie2-build -f /proj/sllstore2017067/project6/Andre/project/ref_genome/GRCh38_r90.all.fa bwtie2`

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled5-e1512928922201.png)
![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled6-e1512929034843.png)

`bowtie2 -x bwtie2 -U /proj/sllstore2017067/project6/Andre/project/datasets/control/control.fastq -S control_mapped_bwtie2.sam`

It took roughly 2 hours for the indexing of the reference genome GRCh38_r90.all.fa using Bowtie2, the same reference genome used in STAR indexing. After this job was finished and control reads were being mapped to the index genome, I started working with SAMtools, thus (1) indexing the same reference genome - obtaining a .fa.fai file -, (2) converting the .sam file to .bam file of the control reads aligned using STAR and (3) sorting the .bam file.

(1) `samtools faidx /proj/sllstore2017067/project6/Andre/project/ref_genome/GRCh38_r90.all.fa`

(2) `samtools import /proj/sllstore2017067/project6/Andre/project/ref_genome/GRCh38_r90.all.fa.fai /proj/sllstore2017067/project6/Andre/project/datasets/control/control_mapped/Aligned.out.sam /proj/sllstore2017067/project6/Andre/project/datasets/control/control_STAR.bam`

(3) `samtools sort /proj/sllstore2017067/project6/Andre/project/datasets/control/control_star.bam -o /proj/sllstore2017067/project6/Andre/project/datasets/control/control_mapped_STAR_sorted.bam`

It would be ideal to develop a pipeline to run all these commands in a smoother and more automated way. For now, and mainly due to time constraints, I'll proceed with individual commands.

**update 2**

Control reads are now aligned using BowTie2 (after 3 hours) and I'll run the same three previous commands to obtain a sorted .bam file to control reads aligned by BowTie2 as well. Will also do some cleaning and renaming of the files and folder structure.