# R Packages
For this section of the tutorial, I will provide you with a ```.Rmd``` file to work through to perform a differential gene expression analysis. Please install the following packages in R before beggining the analysis:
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
```

If ```install.packages()``` does not work, then the package is available at ```BiocManager::install()```. The one exception is ```fgsea``` which we will pull from github. 

# Goals of the Analysis:
In the [published paper](https://www.sciencedirect.com/science/article/pii/S0014482719305646?via%3Dihub), the bioinformatician performs a DE analysis and provides a top 5 list of enriched pathways for each comparison.

Let's try to make this analysis more visually appealing by using various R packages to portray the same information in a more concise manner. 

If time permits, we can take the analysis further by performing a co-expression analysis on the DE genes. Co-expression infers co-regulation thus identifying upregulated subnetworks will provide valuable information on perturbed biological pathways mediated by tumor exosomes.  