To estimate the abundance of transcripts in our bulk RNA-Seq samples, we will use ```kallisto quant```.

```
kallisto quant -i $reference -o /Quantification/$prefix --bias R1.fastq.gz R2.fastq.gz
```

*  ```-i``` is the indexed genome file generated in the previous step. Provide the full file name including the extension you chose. 
* ```-o``` specifies the directory to be made. 
* ```--bias``` performs sequence based bias correction
* ``` R1, R2``` self explanatory.

For the full list of available flags to pass to kallisto, please refer to ```kallisto quant``` on the command line, or view them at this [link](https://pachterlab.github.io/kallisto/manual). 

### Output Files
Kallisto will output a directory for each sample containing:
1. abundance.h5 
2. abundance.tsv
3. run_info.json

The two abundance files contain transcript quantification information. For downstream analysis we can use either the .h5 file or the .tsv file. The difference between the .h5 and .tsv file is the .h5 file contains bootstrapping information if the option was specified during kallisto quant. This is for downstream analysis using Sleuth.

We did not specify the ```-bootstrap``` option, thus we can use either the .h5 or .tsv file for analysis in R as they are identical. 

#### A note on output structure
When running kallisto quant, I set the output directories be the same name as the sample files that are being analysed. This makes it easy to read the samples into R and connect them to the corresponding metadata (metadata contains a "samples" column. Use this as a Key to match your Kallisto directories to the metadata).
 