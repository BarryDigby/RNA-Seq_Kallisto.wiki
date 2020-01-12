# Kallisto Index
Before aligning reads to the reference cDNA Transcriptome, we will need to index it for fast access in the quantification step. Below is a section of code that performs cDNA indexing from the ```kallisto_quant_SE.nf``` script that is available in the ***<> code*** section of this repository.

```nextflow 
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
```

This script gives the path to the ```Homo_sapiens.GRCh38.cdna.all.fa``` file and specifies it as a input file. There is no need to set this as a channel, as it is a single file that will be used once. The output ```GRCh38.cDNA.idx into indexed_transcriptome``` tells nextflow to collect the output so it can be used in a downstream process. 

*N.B* Kallisto only outputs one indexed reference file, unlike Bowtie (bt2) or Hisat2 (ht2).