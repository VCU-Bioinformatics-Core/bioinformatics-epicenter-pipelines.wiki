# Overview of the RNA-seq Pipeline

## Description

### Pipeline Source & Version
`nf-core/rnaseq` ([Version 3.17.0](https://nf-co.re/rnaseq/3.17.0/))<br>

### Overview
Briefly, this pipeline is able to take raw fastq data as input to generate several QC metrics, intermediate steps, and gene expression counts. Created by the nf-core, this pipeline includes many of the best practices and includes this large multiple step processing as shown below:

<img src="https://raw.githubusercontent.com/nf-core/rnaseq/3.17.0/docs/images/nf-core-rnaseq_metro_map_grey.png" alt="Alt text" width="80%"><br>

### Available Reference Files
Given the constant change of bioinformatics resources we also permit researchers to select reference files that are commonly used across the field. We currently support:
- GENCODE v30
- RefSeq v120
- Others...

## First Pass Deliverables
* Estimated processing turnaround times: 1 day for approximately 50 samples (each containing approximately XX million reads)
* Table with gene expression counts
* QC report for summarizing all samples together
* Differential expression results (based on submitted meta/clinical data)

## Post Hoc Deliverables
* Pathway analyses of specific gene sets
* PCA plots with class based styling (colors, markers, etc) 
* Additional different expression results (based on newly provided meta/clinical data)

<!--
Note: this website is technical facing, for an "at a glance" understanding of the Bioinformatics Shared Resource, for other resources please visit the link here: [Massey Website: About the Bioinformatics Shared Resource](https://www.masseycancercenter.org/research/shared-resource-cores/bioinformatics/)

**Pipelines**: Currently we utilize standardized pipelines for [RNA-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/RNA%E2%80%90seq-Overview), [ChIP-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/Peak-Calling-Overview), [ATAC-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/Peak-Calling-Overview), and [scRNA-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/scRNA%E2%80%90seq-Overview) that come from the [nf-core](https://nf-co.re/) team. By using these pipelines we hope to contribute to reproducibility of your studies. We also have custom pipelines for WGS that are documented here. If you find a pipeline of interest within the nf-core website we would be happy to have a consultation where we can discuss the feasibility of running this pipeline for your dataset(s).-->