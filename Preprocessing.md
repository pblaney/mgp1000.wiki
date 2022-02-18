The first major key to effective comprehensive analysis is consistent and reliable data preprocessing. The MGP1000 achieves this using well documented and tested best practices for whole-genome sequencing data.

### Input Data
To start, the Preprocessing step accepts as both common forms of sequencing data: raw paired-end FASTQs or previously aligned BAMs. This is the first advantage the MPG1000 brings as most preprocessing pipelines only accept FASTQs as input, however, it is very common for published sequencing data to be in an aligned BAM format. The process implemented for this is outlined by the GATK [here](https://discussions4562.rssing.com/chan-67237868/all_p604.html).

Tools - Command:
* [GATK - RevertSam (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042914631-RevertSam-Picard-)
* [Biobambam2 - bamtofastq](https://gitlab.com/german.tischler/biobambam2)

### Basic Pre-Alignment Read Quality Control
Once data is in FASTQ format, the next steps are basic read trimming and evaluation for quality control.

Tools - Command:
* [Trimmomatic - PE](http://www.usadellab.org/cms/index.php?page=trimmomatic)
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

### Alignment
The quality-controlled, paired-end reads are now aligned to the reference genome with BWA-MEM algorithm. The output SAM file from BWA is then piped directly into two processes that: convert the SAM to BAM format then sort based on query name. Finally, a quality control check is performed based on the flags assigned to each read.

Tools - Command:
* [BWA - MEM](http://bio-bwa.sourceforge.net/bwa.shtml)
* [Sambamba - view](https://lomereiter.github.io/sambamba/docs/sambamba-view.html)
* [Sambamba - sort](https://lomereiter.github.io/sambamba/docs/sambamba-sort.html)
* [Sambamba - flagstat](https://lomereiter.github.io/sambamba/docs/sambamba-flagstat.html)


