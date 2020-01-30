## Module 2 (30 mins)

## Kallisto
The paper for kallisto can be found [at this link](https://www.nature.com/articles/nbt.3519.pdf). A good breakdown of the paper and its concepts are available [here](http://tinyheero.github.io/2015/09/02/pseudoalignments-kallisto.html). 

#### Reference cDNA 
Using Stringtie for RNA-Seq, we aligned to the human reference genome. However, when using Kallisto, we will be aligning reads directly to _cDNA/Transcriptome_ sequences. For this tutorial, we will use ENSEMBL as the reference. The reference file is hosted at `/data/MA5112/Practicals/RNA-Seq/Kallisto/Reference` and does not need to be copied to your directory. 

### Obtaining GRCh38 cDNA for future analyses: 
Go to: https://www.ensembl.org/info/data/ftp/index.html

Scroll down until it lists all available Homo sapiens reference files: 

![](https://github.com/BarryDigby/RNA-Seq_Kallisto/blob/master/Images/Screenshot%20from%202020-01-04%2014-33-14.png)

Select cDNA "FASTA" and download **Homo_sapiens.GRCh38.cdna.all.fa.gz**

### Running the Analysis:
Execute the following code at the top of your directory structure:
```
nextflow -C $HOME/.nextflow/config -bg -q \
run /data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Nextflow/kallisto_quant_SE.nf \
-with-singularity /data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Singularity/RNA-Seq.simg
```

## Script 
``` nextflow
#!/usr/bin/env nextflow

params.transcriptome = "/data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Reference/Homo_sapiens.GRCh38.cdna.all.fa"
transcriptome_fasta = file( params.transcriptome )

read_ch = Channel.fromPath("/data/MA5112/Practicals/RNA-Seq/Kallisto_Practical/Data/*.fastq.gz")

process Index_Transcriptome{
        publishDir "Reference/", mode:'copy'

        input:
        file transcriptome_fasta

        output:
        file "GRCh38.cDNA.idx" into indexed_transcriptome

        script:
        """
        kallisto index -i GRCh38.cDNA.idx ${transcriptome_fasta}
        """
}

process Quantification {
        publishDir "Kallisto_Quant/", mode:'copy'

        input:
        file reads from read_ch
        file index from indexed_transcriptome

        output:
        file "*" into kallisto_out_dirs

        script:
        """
        export BN=`cut -d'.' -f1<<<${reads}`
        kallisto quant --single -l 200 -s 30 -i ${index} -t ${task.cpus} -o \$BN --bias ${reads}
        """
}
```
*  ```-i``` is the indexed genome file generated in the previous step. Provide the full file name including the extension you chose. 
* ```-o``` specifies the directory to be made. 
* ```-l``` average insert length. 
* ```-s``` average insert length standard deviation.
* ```--bias``` performs sequence based bias correction.
* The bash command simply cuts up strings according to the specified delimiter. To use a bash variable within a nextflow script, you must use *export* and escape the variable $ with a backslash for groovy to recognise it.

For the full list of available flags to pass to kallisto, please refer to ```kallisto quant``` on the command line, or view them at this [link](https://pachterlab.github.io/kallisto/manual). 

**N.B** This script is for Single-End reads. For Paired End reads, use the ```kallisto_quant_PE.nf``` script in this repository. Paired End reads do not require the ```-l``` or ```-s``` flags, as these can be determined automatically from the reads.

### Output Files
Kallisto will output a directory for each sample containing:
1. abundance.h5 
2. abundance.tsv
3. run_info.json

The two abundance files contain transcript quantification information. For downstream analysis we can use either the .h5 file or the .tsv file. The difference between the .h5 and .tsv file is the .h5 file contains bootstrapping information if the option was specified during kallisto quant. This is for downstream analysis using Sleuth.

We did not specify the ```-bootstrap``` option, thus we can use either the .h5 or .tsv file for analysis in R as they are identical. 

#### A note on output structure
When running kallisto quant, set the output directories as the same name as the sample files that are being analysed. This makes it easy to read the samples into R and connect them to the corresponding metadata (metadata contains a "samples" column. Use this as a Key to match your Kallisto directories to the metadata).

## Move files to laptop
tarzip the directory and move it to Mojo
```
tarzip kallisto.tar.gz Kallisto_Quantification/

sftp username@mojo.nuigawlay.ie
> put kallisto.tar.gz
```
