While cancer genome analysis focuses on the malignant tumor cells, it is also critical to properly characterize the germline variants that each individual carries. This module utilizes the GATK's robust and scalable [germline Best Practices workflow](https://gatk.broadinstitute.org/hc/en-us/articles/360035890411).

### Input Data
To start, the Germline module accepts a sample sheet CSV file where each line is the normal BAM filename followed by the tumor BAM filename. These BAMs need to be located in the assigned input directory (by default, this is `input/preprocessedBams` but can be changed by providing the absolute path via the `--input_dir` option)

### SNP and InDel Variant Calling
Germline variants are called using GATK4 HaplotypeCaller in a highly parallel manner to produce a GVCF per-interval per-sample. All per-interval GVCFs are sorted and merged per-sample. 

Tools - Command:
* [GATK - HaplotypeCaller](https://gatk.broadinstitute.org/hc/en-us/articles/360042913231-HaplotypeCaller)
* [GATK - SortVcf (Picard)](https://gatk.broadinstitute.org/hc/en-us/articles/360042914491-SortVcf-Picard-)

### Cohort-Level Joint Genotyping
To leverage the ever increasing size of WGS dataset, the GVCFs of all input samples will be combined into a singular cohort-level GVCF that will allow for joint genotyping.

Tools - Command:
* [GATK - CombineGVCFs](https://gatk.broadinstitute.org/hc/en-us/articles/360042914111-CombineGVCFs)
* [GATK - JointGenotype](https://gatk.broadinstitute.org/hc/en-us/articles/360042914991-GenotypeGVCFs)

### Filtering, Variant Quality Score Recalibration, and Normalization
First, the SNP and InDel calls are refined by filtering out all sites with [extreme z-score for excess heterozygosity](https://github.com/gatk-workflows/broad-prod-wgs-germline-snps-indels/blob/master/JointGenotypingWf.wdl). Next, the remaining SNPs and InDels are recalibrated and normalized.

Tools - Command:
* [GATK - VariantFiltration](https://gatk.broadinstitute.org/hc/en-us/articles/360042477652-VariantFiltration)
* [GATK - SelectVariants](https://gatk.broadinstitute.org/hc/en-us/articles/360042913071-SelectVariants)
* [GATK - VariantRecalibrator](https://gatk.broadinstitute.org/hc/en-us/articles/360042914791-VariantRecalibrator)
* [GATK - ApplyVQSR](https://gatk.broadinstitute.org/hc/en-us/articles/360042477792-ApplyVQSR)
* [BCFtools - norm](https://samtools.github.io/bcftools/bcftools.html#norm)

### Variant Annotation


### Ancestry Composition Likelihood Estimation

