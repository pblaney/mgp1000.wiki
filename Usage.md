The main README of the repository covers the basic usage of all steps of the pipeline. Therefore, this page will act as a supplement.

## Batch Submission of Pipeline Steps
Some HPC's require every job be wrapped into a batch submission. While Nextflow allows for easy handling of submissions for each child process, the overhead parent process is running in the background of the login node when using the direct submission method via a `nextflow run` command albeit using very little resources. In the event the user is required to submit the overhead parent process as a batch submission, there is a script within the base directory called `nextflow_run_slurm_submitter.sh` that will accept user-specified parameters for running any step of the pipeline then generate and run a SLURM batch submission script. Below is a usage example for each step and the full help message.

Basic example of batch submission to job scheduler for running **Preprocessing** script.
```
./nextflow_run_slurm_submitter.sh \
    preprocessing.nf \
    batch1 \
    someperson@gmail.com \
    3 \
    "module load java/1.8 nextflow/21.04.3 singularity/3.7.1" \
    "--input_format fastq"
```

Basic example of batch submission to job scheduler for running **Germline Variant Analysis** script.
```
./nextflow_run_slurm_submitter.sh \
    germline.nf \
    batch1 \
    someperson@gmail.com \
    14 \
    "module load java/1.8 nextflow/21.04.3 singularity/3.7.1" \
    "--sample_sheet samplesheet.csv --cohort_name wgs_set --vep_ref_cached no --ref_vcf_concatenated no"
```

Basic example of batch submission to job scheduler for running **Somatic Variant Analysis** script.
```
./nextflow_run_slurm_submitter.sh \
    somatic.nf \
    batch1 \
    someperson@gmail.com \
    7 \
    "module load java/1.8 nextflow/21.04.3 singularity/3.7.1" \
    "--sample_sheet samplesheet.csv --mutect_ref_vcf_concatenated no --annotsv_ref_cached no --vep_ref_cached no"
```

Here is the full help message for the `nextflow_run_slurm_submitter.sh` script.
```
$ ./nextflow_run_slurm_submitter.sh -h
This script will generate a SLURM batch submission script for any pipeline
run command and then submit this to the scheduler

Syntax:
	./nextflow_run_slurm_submitter [-h] [pipelineStepScript] [runId] [userEmail] [estimatedRuntime] "[moduleLoadCmd]" "[pipelineStepOptions]"

Argument Descriptions:
	[-h]			Print this message
	[pipelineStepScript]	The name of the Nextflow script that will be run
	[runId]			The unique ID associated with the run
	[userEmail]		The email address to be sent notifications of pipeline progress
	[estimatedRuntime]	The estimated number of days the pipeline will take to complete
	[moduleLoadCmd]		The text string that will be used to load required modules within the parent SLURM job
	[pipelineStepOptions]	The text string of any pipeline step specific run options

Usage Examples:
	./nextflow_run_slurm_submitter.sh preprocessing.nf batch1 someperson@gmail.com 3 "module load java/1.8 nextflow/21.04.3 singularity/3.7.1" "--input_format fastq"

	./nextflow_run_slurm_submitter.sh germline.nf batch1 someperson@gmail.com 14 "module load java/1.8 nextflow/21.04.3 singularity/3.7.1" "--sample_sheet samplesheet.csv --cohort_name wgs_set --vep_ref_cached no --ref_vcf_concatenated no"

	./nextflow_run_slurm_submitter.sh somatic.nf batch1 someperson@gmail.com 7 "module load java/1.8 nextflow/21.04.3 singularity/3.7.1" "--sample_sheet samplesheet.csv --mutect_ref_vcf_concatenated no --annotsv_ref_cached no --vep_ref_cached no"
```