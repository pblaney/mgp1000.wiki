While cancer genome analysis focuses on the malignant tumor cells, it is also critical to properly characterize the germline variants that each individual carries. This module utilizes the GATK's robust and scalable germline Best Practices workflow.

### Input Data
To start, the Germline module accepts 


as both common forms of sequencing data: raw paired-end FASTQs or previously aligned BAMs. This is the first advantage the MPG1000 brings as most preprocessing pipelines only accept FASTQs as input, however, it is very common for published sequencing data to be in an aligned BAM format. The process implemented for this is outlined by the GATK [here](https://discussions4562.rssing.com/chan-67237868/all_p604.html).