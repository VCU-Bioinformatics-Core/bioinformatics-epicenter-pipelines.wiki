# Overview of the RNA-seq Pipeline

## Description

### Pipeline Source & Version
`nf-core/rnaseq` ([Version 3.17.0](https://nf-co.re/rnaseq/3.17.0/))<br>

### Overview
Briefly, this pipeline takes raw fastq data as input to generate several QC metrics, intermediate steps, and gene expression counts. Created by the nf-core, this pipeline includes many of the best practices and includes this large multiple step processing as shown below:

<img src="https://raw.githubusercontent.com/nf-core/rnaseq/3.17.0/docs/images/nf-core-rnaseq_metro_map_grey.png" alt="Alt text" width="80%"><br>

### Available Reference Files
Given the constant change of bioinformatics resources we also permit researchers to select reference files that are commonly used across the field. We currently support:
- GENCODE v30
- RefSeq v120
- Others...

## First Pass Deliverables
* Estimated processing turnaround times: 1 day for approximately 50 samples (each containing approximately XX million reads)
* Table with gene expression counts
* QC report summarizing all samples together
* Differential expression results (based on submitted meta/clinical data)

## Post Hoc Deliverables
* Pathway analyses of specific gene sets
* PCA plots with class based styling (colors, markers, etc) 
* Additional different expression results (based on newly provided meta/clinical data)
