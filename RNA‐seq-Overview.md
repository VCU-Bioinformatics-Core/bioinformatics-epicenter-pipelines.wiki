# **Introduction**<br>

**Pipeline**: `nf-core/rnaseq` ([version 3.17.0](https://nf-co.re/rnaseq/3.17.0/))<br>

**Description**: Briefly, this pipeline is able to take raw fastq data as input to generate several QC metrics, intermediate steps, and gene expression counts. Created by the nf-core, this pipeline includes many of the best practices and includes this large multiple step processing as shown below:

<img src="https://raw.githubusercontent.com/nf-core/rnaseq/3.17.0/docs/images/nf-core-rnaseq_metro_map_grey.png" alt="Alt text" width="80%"><br>

**Available Reference Files**: Given the constant change of bioinformatics resources we also permit researchers to select reference files that are commonly used across the field. We currently support:
- GENCODE v30
- RefSeq v120
- Others...

**Deliverables**: After gene expression counts are generated we start our major downstream analyses including PCA, differential expression, pathway analyses and more. Please visit <link> for more details.