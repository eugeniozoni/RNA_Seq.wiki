# General Workflow for RNA-Seq analysis

For the details of each step I remind you to the [**RNA-Seq tutorial**](https://github.com/griffithlab/rnaseq_tutorial) of the **griffithlab**

1. Data should be in fastq format
2. Perform quality control of the fastq data
3. Build reference genome with splice sites
4. Align data to reference genome
4. Confirm the strandness of the data, in case run alignment again with correct parameters
5. Count the reads
6. Differential expression analysis