# RNA Seq analysis using Kallisto
***

<center>

|          Module         |  Time  |
|:-----------------------:|:------:|
|    FastQC + Trimming    | 30 min |
| Kallisto Quantification | 30 min |
|     DESeq2 Analysis     | 1 hour |

</center>

## Dataset:
In this analysis, the researcher has captured exosomes from human malignant melanoma cell line (A375) and the human lung cancer cell line (A549) and added them to primary human epidermal melanocytes, (NHEM-c cells). There are triplicates of each cell line: 
* NHEM-c (Control)
* NHEM-c + A549 exosomes (Lung)
* NHEM-c + A375 exosomes (Melanoma)

The researcher is interested in characterising the transcriptional profile of each transfected cell line, in an effort to elucidate the tumor pathways mediated by A375 & A549 tumor exosomes. ![.](https://github.com/BarryDigby/RNA-Seq_Kallisto/blob/master/Images/Screenshot%20from%202020-01-12%2016-41-48.png)

https://www.sciencedirect.com/science/article/pii/S0014482719305646?via%3Dihub

### Data Access:
The FASTQ files for the analysis were retrieved using the SRA-Toolkit ```fastq-dump``` (SRR3939067 - SRR3939075). The GEO page for the analysis can be found [at this link](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM2247542). Further information regarding the sequencing runs for each sample can be found [here](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=SRP079185&o=acc_s%3Aa). 

For the sake of the tutorial, trimmed FASTQ files have been provided at the following location on lugh: ```/data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Data```. 

To run the analysis, `cd` into your directory on lugh:

```bash
cd/data/MSc/2019/username

nextflow -C $HOME/.nextflow/config -bg -q run /data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Nextflow/kallisto_quant_SE.nf -with-singularity /data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Singularity/RNA-Seq.simg 
```

