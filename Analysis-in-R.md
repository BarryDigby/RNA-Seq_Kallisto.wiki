# R Packages
For this section of the tutorial, I will provide you with a ```.Rmd``` file you can find in **<> code**  to work through to perform a differential gene expression analysis. Please install the following packages in R before beginning the analysis:
```R
library(plyr)
library(biomaRt)
library(tximport)
library(rhdf5)
library(gplots)
library(DESeq2)
library(igraph)
library(RColorBrewer)
library(limma)
library(WGCNA)
library(IHW)
library(PCAtools)
library(tidyverse)
library(org.Hs.eg.db)
library(devtools)
#install_github("ctlab/fgsea") #not on bioconductor or R repo
library(fgsea)
library(GOplot)
library(pvclust)
```

If ```install.packages()``` does not work, then the package is available at ```BiocManager::install()```. The one exception is ```fgsea``` which we will pull from github. 

# Goals of the Analysis:
In the [published paper](https://www.sciencedirect.com/science/article/pii/S0014482719305646?via%3Dihub), the bioinformatician performs a DE analysis and provides a top 5 list of enriched pathways for each comparison.

Let's try to make this analysis more visually appealing by using various R packages to portray the same information in a more concise manner. PCA plots, Heatmaps, Circos plots and Enrichment plots can help illustrate the findings of the analysis. 

# Prerequisite Files for Gene Set Enrichment Analysis. 
To perform enrichment analysis on the significant genes captured in this analysis, we will need to download gene sets from the MSigDB collection which can be found [at this link](http://software.broadinstitute.org/gsea/msigdb/collections.jsp). 

Please download both ```c2.cp.kegg.v7.0.symbols.gmt``` and ```c5.bp.v7.0.symbols.gmt``` files. These files can be found under **C2 Curated Gene Sets: Kegg** and **C5 GO Gene Sets: Biological Processes (BP)**, respectively. 

For each GMT file download, select "Gene Symbols". (We could use Entrez ID and map our ENSEMBL Gene ID to Entrez, but Symbols are more recognisable). 