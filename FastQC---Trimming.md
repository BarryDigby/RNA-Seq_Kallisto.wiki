## Module 1 (30 mins)
Make sure you are in your own directory at `/data/MSc/2019/yourname`. We will be running the analysis on files hosted in the `/data/MA5112`, but there is no need to copy the files to your directory. 

``` 
pwd
```

Again, make sure you are on `data/` in your own directory. Run the following command and I will talk you through the files as the analysis runs:

## Run FastQC + MultiQC

```
nextflow -C $HOME/.nextflow/config \
-bg -q run /data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Nextflow/Raw_read_QC.nf \
-with-singularity /data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Singularity/QC.simg
```                                                                     

 * `-C` Tells nextflow to use the user specified configuration file.
 * `-bg` Execute nextflow in the background
 * `-q` Non verbose output
 * `run` The command used to execute a pipeline project
 * `-with-singularity` execute the pipeline within a singularity image. 

## Nextflow configuration file
The configuration file passed to the above command interacts with SLURM in order to request resources for our pipelines, and tells it where to mount (i.e where the data files are). 

```
less $HOME/.nextflow/config
```

## Script + Output
The script to run FastQC and MultiQC on the raw reads is available in the **<> code** section of this repository as ```Raw_read_QC.nf```. 

```nextflow
#!/usr/bin/env nextflow

params.reads = "/data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Data/*{1,2}.fastq.gz"
Channel
        .fromFilePairs( params.reads )
        .set { read_files_fastqc }

process fastqc {
        publishDir "fastqc/Pre-Trim/", mode: 'copy'

        input:
        set val(name), file(reads) from read_files_fastqc

        output:
        file "*_fastqc.{zip,html}" into fastqc_results

        script:
        """
        fastqc -q $reads
        """
}

process multiqc {
        publishDir "fastqc/Pre-Trim/", mode: 'copy'

        input:
        file ('*') from fastqc_results.collect().ifEmpty([])

        output:
        file "multiqc_report.html" into multiqc_report
        file "multiqc_data"

        script:
        """
        multiqc .
        """
}
```

### Inspect output 
```
cd fastqc/Pre-Trim
mv multiqc_report.html multiqc_tutorial2.html

sftp username@mojo.nuigalway.ie
> put multiqc_tutorial2.html
```
Open a new terminal and `"get"` the file from mojo. 

For RNA-Seq experiments, the main statistics you should worry about are:
* Adapter Contamination
* Sequence length distribution
* Per Sequence Quality Scores

### Adapter Contamination
![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/fastqc_adapter_content_plot.png)

There is a small amount of adapter contamination in each sample that we must trim before aligning reads. 

### Sequence Length Distribution
Uniform sequence distribution length is typical from an Illumina sequencing run. Widely varying sequence length distributions indicate that the reads have been trimmed in some manner, and you are not working with 'Raw data'.
**N.B**: For miRNA sequencing, the aim is to have the sequence length distribution peak at ~22nt. 

### Per Sequence Quality Scores
![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/fastqc_per_sequence_quality_scores_plot.png)

### Overview
![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/fastqc-status-check-heatmap.png)

*** 

## Trimming + FastQC
Now we will execute a nextflow script to perform adapter trimming and quality filtering on the raw reads. Move back to your directory at `/data/MSc/2019/username`. For this step, run the following block of code in your directory: 
```
nextflow -C $HOME/.nextflow/config \
-bg -q run /data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Nextflow/Trim_reads_QC.nf \
-with-singularity /data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Singularity/QC.simg
```

## Script
Lets walk through the script to perform adapter trimming, available as `Trim_reads_QC.nf` in the **<> code section of this repository** :
``` nextflow
#!/usr/bin/env nextflow

params.reads = "/data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Data/*r{1,2}.fastq.gz"
Channel
        .fromFilePairs( params.reads )
        .set { input_fq }

process bbduk {
        publishDir "trimmed_reads/", mode: 'copy'

        input:
        set val(key), file(reads) from input_fq

        output:
        file "*trimmed.fastq.gz" into fastqc_input
        file "*.stats.txt"

        script:
        """
        bbduk \
        -Xmx4g \
        in1=${reads[0]} \
        in2=${reads[1]} \
        out1=${key}_r1.trimmed.fastq.gz \
        out2=${key}_r2.trimmed.fastq.gz \
        literal=AGATCGGAAGAG \
        minlen=30 \
        ktrim=r \
        k=12 \
        qtrim=rl \
        trimq=20 \
        stats=${key}.stats.txt
        """
}

process fastqc {
        publishDir "fastqc/Post-Trim/", mode: 'copy'

        input:
        set val(pair_id), file(trimmed_reads) from fastqc_input

        output:
        file "*.{zip,html}" into fastqc_output

        script:
        """
        fastqc -t 8 -q ${trimmed_reads}
        """
}

process multiqc {
        publishDir "fastqc/Post-Trim/", mode:'copy'

        input:
        file("*") from fastqc_output.collect().ifEmpty([])

        output:
        file "multiqc_report.html" into multiqc_report
        file "multiqc_data"

        script:
        """
        multiqc .
        """
}
```

#### BBDUK flags:
##### Generic Flags:
 * `-Xmxg` A java memory configuration
 * `in1`, `in2` paired end reads
 * `out1`, `out2` trimmed output pair
##### Adapter removal
 * `literal` partial string of the illumina universal adapter. Alternative is to use `ref` and provide a path to a file of adapters in FASTA format. 
 * `k` specifies the kmer size to use (must be at most the length of the adapters)
 * `ktrim -r` trim from the right of the read
##### Quality filter
 * `minlen` minimum length of output reads
 * `qtrim` perform quality filtering at the 5' and 3' ends (rl). Can use sliding window (w)
 * `trimq` trim bases below a PHRED score of 20.

### Output files:
```
cd fastqc/Post-Trim

mv multiqc_report.html multiqc_trimmed.html

sftp username@nuigalway.ie
> put multiqc_trimmed.html
```

