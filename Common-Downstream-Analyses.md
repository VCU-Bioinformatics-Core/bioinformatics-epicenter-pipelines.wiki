# Common Downstream Analyses


## Differential Analysis

For **integer/count** based data we use [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) and for **decimals/continuous** data we use [limma](https://bioconductor.org/packages/release/bioc/html/limma.html). The main deliverables we offer is a table of results with **adjusted P-values** using **Benjamini-Hochberg**. For lipidomics datasets we recommend the **sequential goodness of fit (SGoF)** P-Value correction. For these types of analyses you can expect a volcano plot (check below) of your results plus an excel file for your own review.

<img src="https://training.galaxyproject.org/training-material/topics/transcriptomics/images/rna-seq-viz-with-volcanoplot/volcanoplot.png" alt="volcano.png" width="40%">

*Data requirements*: Samples with different class/treatment/condition where each class contains several samples for a successful analysis. It can be difficult to give you an exact number of samples, we recommend finding at least 10 samples from each class.

## Principal Component Analysis (PCA)

We are often asked to produce PCA plots. Including your class metadata is key to coloring PCA plots with the labels you are interested in. 

<img src="https://external-preview.redd.it/sS_GFhS_OsMz6x0euch2EmKFeGKHjF2vzWpxguw6U0s.jpg?auto=webp&s=d121e3bb7d19edaeef99db3a098242a4443fb9f3" alt="pca.jpg" width="40%">

## Batch Corrections

In some cases you data may require **batch correction** for which we utilize **BatchQC**. For integer/count based data we utilize XX whereas for decimal/continuous data we utilize YY. Below is an example of batch effects as show within ["Introduction to BatchQC"](https://www.bioconductor.org/packages/release/bioc/vignettes/BatchQC/inst/doc/BatchQC_Intro.html):

<img src="https://github.com/user-attachments/assets/cae620ee-da16-4a31-b409-f4d640a65eef" width="60%"><br>

In this example we can see that samples are clustering based on batches rather than conditions, a clear sign of batch effects.

## Pathway/Gene Set Enrichment Analyses

<img src="https://github.com/user-attachments/assets/ac5d8776-a77e-4c7a-aee3-7be8753e6abd" alt="GO_Biological_Process_2023_bar_graph.png" width="40%">

In addition to our pipeline we also provide results table where you can copy and paste your genes into your favorite gene set enrichment software. A few we recommend are:
* Enrichr - https://maayanlab.cloud/Enrichr/enrich
* GSEA & GenePattern - https://www.genepattern.org/#gsc.tab=0