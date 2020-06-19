# Download the raw data
The raw data from the GEO repository can be consulted [here](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE103990). The complete description of the study, the samples used and the design of the experiment is reported in the GEO page.

## Copy the data to the cluster
After making the relevant folders that you want to give to your project, you can download that data to the ubelix cluster by loading the **sratoolkit** module and using the *fastq-dump* function. Save the script below as *fastq.sh* bash script. 

More info on the **sratoolkit** are available [**here**](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/) and for the **fastq-dump** [**here**](https://ncbi.github.io/sra-tools/fastq-dump.html).

``` 
module add vital-it/7
module add UHTS/Analysis/sratoolkit/2.9.6.1
fastq-dump --split-3 $1 -O $HOME/bladder_fastq
```
Create a list of SRR accession (one accession SRR ID per line and save as .txt). Then you can call the script above by making executable the following bash lines. This will download all the .SRA files in the folder that will be created by the *fastq-dump* function and convert them into .fastq automatically.
```
#!/bin/bash
# for every SRR in the list of SRRs file
for srr in $(cat ~/SRR_list/SRR_Acc_List.txt)
do
# call the bash script that does the fastq dump, passing it the SRR number next in file
sbatch fastq.sh $srr
done
```

