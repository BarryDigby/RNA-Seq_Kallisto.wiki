To estimate the abundance of transcripts in our bulk RNA-Seq samples, we will use ```kallisto quant```. The following snippet of code is taken from ```kallisto_quant_SE.nf``` in the **<> code** section.

```nextflow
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

        kallisto quant --single -l 550 -s 50 -i ${index} -t ${task.cpus} -o \$BN --bias ${reads}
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
 