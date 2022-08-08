While cancer genome analysis focuses on the malignant tumor cells, it is also critical to properly characterize the germline variants that each individual carries. This module utilizes the GATK's robust and scalable [germline Best Practices workflow](https://gatk.broadinstitute.org/hc/en-us/articles/360035890411).

### Input Data
To start, the Germline module accepts a sample sheet CSV file where each line is the normal BAM filename followed by the tumor BAM filename. These BAMs need to be located in the assigned input directory (by default, this is `input/preprocessedBams` but can be changed by providing the absolute path via the `--input_dir` option)

