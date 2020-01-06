To estimate the abundance of transcripts in our bulk RNA-Seq samples, we will use ```kallisto quant```.

```
kallisto quant -i $reference -o /Quantification/$prefix --bias R1.fastq.gz R2.fastq.gz
```

**  -i is the indexed genome file generated in the previous step. 