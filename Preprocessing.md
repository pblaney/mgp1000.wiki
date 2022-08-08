The first major key to effective comprehensive analysis is consistent and reliable data preprocessing. The MGP1000 achieves this using well documented and tested best practices for whole-genome sequencing data.

### Input Data
To start, the Preprocessing module accepts as both common forms of sequencing data: raw paired-end FASTQs or previously aligned BAMs. This is the first advantage the MPG1000 brings as most preprocessing pipelines only accept FASTQs as input, however, it is very common for published sequencing data to be in an aligned BAM format. The process implemented for this is outlined by the GATK [here](https://discussions4562.rssing.com/chan-67237868/all_p604.html).

Additionally, the Preprocessing module can handle lane split FASTQs. The files are concatenated as an internal process so the original input files are unaltered and the resulting merged R1/R2 FASTQs are deposited in the `output/preprocessing/laneMergedFastqs` directory.
The following naming conventions are supported:
* `*_L00[1-9]_R[12]`
* `*_00[1-9]_R[12]`
* `*_R[12]_00[1-9]`

Tools - Command:
* [GATK - RevertSam (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042914631-RevertSam-Picard-)
* [Biobambam2 - bamtofastq](https://gitlab.com/german.tischler/biobambam2)

### Pre-Alignment Read Quality Control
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

### Post-Alignment Read Quality Control
Next, to ensure BAMs are high-quality and prepared for downstream analysis, all mate-pair information is verified and fixed, if needed. This is followed by sorting the BAM by genomic coordinate and duplicate alignments are identified and removed. An additional quality control check is performed based on the flags assigned to the remaining reads.

Tools - Commands:
* [GATK - FixMateInformation (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042914471-FixMateInformation-Picard-)
* [GATK - SortSam (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042914571-SortSam-Picard-)
* [Sambamba - markdup](https://lomereiter.github.io/sambamba/docs/sambamba-markdup.html)

### Base Quality Score Recalibration
The final step in the post-alignment quality improvement process is the BQSR which is considered a best practice as well. This improves the alignment by accounting for multiple covariates as identified by the GATK. For run-time purposes, the input BAM is [downsampled to 10% of reads](https://github.com/broadinstitute/gatk-docs/blob/master/gatk3-methods-and-algorithms/Base_Quality_Score_Recalibration_(BQSR).md), as opposed to the entire BAM, to be used for generating the recalibration table. The end result of this is the final output BAM that is ready for use in the Germline Variant Analysis and Somatic Variant Analysis steps.

Tools - Commands:
* [GATK - DownsampleSam (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042913891-DownsampleSam-Picard-)
* [GATK - BaseRecalibrator](https://gatk.broadinstitute.org/hc/en-us/articles/360042477672-BaseRecalibrator)
* [GATK - ApplyBQSR](https://gatk.broadinstitute.org/hc/en-us/articles/360042476852-ApplyBQSR)

### Final Quality Control
The last processes in the Preprocessing are evaluation of quality control metrics that are crucial for reporting: Coverage and GC content bias.

Tools - Commands:
* [GATK - CollectWgsMetrics (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042477632-CollectWgsMetrics-Picard-)
* [GATK - CollectGcBiasMetics (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042914131-CollectGcBiasMetrics-Picard-)
