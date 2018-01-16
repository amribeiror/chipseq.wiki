I'm (finally) starting the project.

Just logged in on Uppmax, all data sets are there, and I will post new updates here very soon.
Files are accessible at /proj/sllstore2017067/project6/Andre.

**update 1**

* successfully copied data files to working directory home/arosa/project

* successfully created a set of folders and files within the working directory, e.g. /data, /ref_genome, /ref_genome/star_indexed, sbatch.sh

* successfully downloaded last version of human reference genome via the UNIX command
`rsync --copy-links --recursive --times --verbose rsync://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.26_GRCh38.p11 .`

* Am now indexing the reference genome using STAR via the command
`STAR --runMode genomeGenerate --genomeDir /ref_genome/star_indexed --genomeFastaFiles /ref_genome/GCA_000001405.26_GRCh38.p11 --runThreadN 2`

**update 2**

As I suspected, the last command did not work as 'STAR:command not found'. I used 'module avail' and 'module keyword star' to find STAR on Uppmax (star/2.5.3a). For the command 'module add star/2.5.3a' to work I had to add bioinfo-tools first, which I did with the command 'module add bioinfo-tools' (followed by 'module add star/2.5.3a'). 'Module list' confirmed which modules were added. Using the flag --h on star I know how to use star to index the reference genome.

From the papers I read, I know STAR is one of the fastest, memory-intensive mapping algorithms. I also know that the algorithm performs better when the default parameters are optimised so I had a brief look on STAR's user manual and decided to index the genome with annotated files (GTF format) which I downloaded to the folder /annotations with the command 'wget ftp://ftp.ensembl.org/pub/release-90/gtf/homo_sapiens/Homo_sapiens.GRCh38.90.gtf.gz'. At the moment, I don't understand why Ensembl has a 'release 90' to GRCh38 while NCBI has a 'patch 11' and if using a GTF annotations file from release 90 in a patch 11 reference genome may lead to any problem. I should come back to this later.

`STAR --runMode genomeGenerate --genomeDir /ref_genome/star_indexed --genomeFastaFiles /ref_genome/GCA_000001405.26_GRCh38.p11 --runThreadN 8 --sjdbGTFfile /annotations/Homo_sapiens.GRCh38.90.gtf`

I've been running into some problems to index the reference genome, so I downloaded the fasta file release 90 from Ensembl with the following commands:

`wget ftp://ftp.ensembl.org/pub/release-90/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{MT,X,Y}.fa.gz`

`wget ftp://ftp.ensembl.org/pub/release-90/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{1..22}.fa.gz`

`gunzip -c Homo_sapiens.GRCh38.dna.chromosome.* > GRCh38_r90.all.fa`

I don't understand why can't I do the indexing from a bash command inside the sbatch.sh script and running the job via the command 'sbatch [options here] sbatch.sh'. I'm running the command as a normal UNIX command.

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled-e1512218601979.png)

**update 3**

Just canceled the previous job as the STAR indexing has to run via sbatch.

In sbatch I have the command `star --runMode genomeGenerate --genomeDir ref_genome/star_indexed --genomeFastaFiles ref_genome/GRCh38_r90.all.fa --runThreadN 8 --sjdbGTFfile ref_genome/annotations/Homo_sapiens.GRCh38.90.gtf` and I run sbatch via this command `sbatch -A g2017020 -t 2:00:00 -p core -n 8 -o my_job_name.txt sbatch.sh` and get this error: "EXITING because of INPUT ERROR: could not open genomeFastaFile: ref_genome/GRCh38.r90.all.fa". I know the problem is the location of the files but I don't understand in which folder is sbatch located and from which location does the job that I submit actually runs.

**update 4**

I had to compare the directories used in the sbatch script in Lab2 and see how folders are organized in the Rackham cluster to see that I have to add "/home/arosa/project/" BEFORE each directory in the command inside the sbatch script.

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled1-e1512222709800.png)

![](https://tsugadiversifolia.files.wordpress.com/2017/12/untitled3-e1512329806516.png)

** update 5**

STAR indexing ended and I shared the files with my colleagues so that we use the same indexing and reference genome. Ideally, one of us could use a different mapper to see how different algorithms perform differently (or not) and discuss different approaches.