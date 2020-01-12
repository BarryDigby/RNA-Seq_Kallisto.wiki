# Reference cDNA 
In the previous RNA-Seq tutorial, we aligned to the human reference genome. However, when using Kallisto, we will be aligning reads directly to _cDNA/Transcriptome_ sequences. For this tutorial, we will use ENSEMBL as the reference. 

The human cDNA reference transcriptome is provided for you at the following location: ```/data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Reference/Homo_sapiens.GRCh38.cdna.all.fa```. 

### Obtaining GRCh38 cDNA for future analyses: 
Go to: https://www.ensembl.org/info/data/ftp/index.html

Scroll down until it lists all available Homo sapiens reference files: 

![](https://github.com/BarryDigby/RNA-Seq_Kallisto/blob/master/Images/Screenshot%20from%202020-01-04%2014-33-14.png)

Select cDNA "FASTA" and download **Homo_sapiens.GRCh38.cdna.all.fa.gz**