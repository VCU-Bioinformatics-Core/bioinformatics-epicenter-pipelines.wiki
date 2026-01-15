# ATAC-seq Step by Step Guide

## Table of Contents

- [Introduction](#introduction)
  - [Pipeline Source and Version](#pipeline-source-and-version)
- [Preparing Your Environment](#preparing-your-environment)
- [Project Directory Setup](#project-directory-setup)
- [Preparing Your Data](#preparing-your-data)
  - [Step 1) Make raw data available in the nextflow project directory](#step-1-make-raw-data-available-in-the-nextflow-project-directory)
  - [Step 2) Create a config file](#step-2-create-a-config-file)
  - [Step 3) Create and edit the sample sheet](#step-3-create-and-edit-the-sample-sheet)
- [Running the Pipeline](#running-the-pipeline)
  - [Method 1. Using a params.yaml file (**recommended**)](#method-1-using-a-paramsjson-file-recommended)
    - [Step 1) Create the params.yaml file](#step-1-create-the-paramsyaml-file)
    - [Step 2) Run the NextFlow command in tmux](#step-2-run-the-nextflow-command-in-tmux)
  - [Method 2. Including parameters on the command line](#method-2-including-parameters-on-the-command-line)
- [Appendix](#appendix)
  - [Reference Genome Index Generation](#reference-genome-index-generation)
  - [Existing Reference Genome Usage](#existing-reference-genome-usage)
  - [Genomes that have already been compiled](#genomes-that-have-already-been-compiled)
- [Important Notes & FAQs](#important-notes--faqs)

## Introduction

This document provides a standardized procedure for setting up and running the `nf-core/atacseq` pipeline on the `cardinal.som.vcu.edu` server.

### Pipeline Source and Version

`nf-core/atacseq` ([Latest stable release](https://nf-co.re/atacseq/2.1.2))  
`BISR Template Repo` [VCU-Bioinformatics-Core/nf-core-atacseq](https://github.com/VCU-Bioinformatics-Core/nf-core-atacseq)

## Preparing Your Environment
- The following modules must be loaded if you are running nf-core from the command line. Otherwise, these commands can be loaded in the bash or slurm script:

```bash
spack load singularity
spack load nextflow@25.04.0
spack load openjdk@17.0.11_9
spack load miniforge3@24.3.0-0
```

## Project Directory Setup
To get your project started, follow one of the methods below to set up your Nextflow working directory.

### Using the GitHub Template Repository
BISR has a template GitHub repository you can utilize to set up your project directory, or you can follow the instructions below to set up manually without GitHub. 

- Navigate to the BISR GitHub organization [VCU-Bioinformatics-Core](https://github.com/VCU-Bioinformatics-Core)
- Create a new GitHub repository for your project, and select the BISR template project from the template drop-down menu ([VCU-Bioinformatics-Core/nf-core-atacseq](https://github.com/VCU-Bioinformatics-Core/nf-core-atacseq))
- Give your new project a different name and clone the repository you just created to Apollo. This will be your top-level project directory. 
- Follow the instructions in "Preparing Your Data" section to update the repository for your project.

### Manual Project Directory Setup

Create a top-level Nextflow directory for your project with a unique name. All input and output files will be stored here.

Each Nextflow project directory must contain the following elements before executing:

- raw_data/ — a subdirectory with symlinks to all original raw FASTQ files that will be processed
- nextflow.config — a configuration file for Nextflow (see [Create a config file](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/RNA-seq-Step-by-Step-Guide/_edit#step-2-create-a-config-file)
)
- samplesheet.csv — a sample sheet listing all the samples and their corresponding FASTQ files (see [Create a sample sheet](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/RNA-seq-Step-by-Step-Guide/_edit#step-3-create-and-edit-the-sample-sheet)
)

Optional elements:
- **nf-params.yaml** — a parameter specification file that can be used instead of including them in the Nextflow run command.
- **command.sh** — a bash or slurm script that contains the Nextflow run command, and parameters if no params.yaml file is specified.


## Preparing Your Data
### Step 1) Make raw data available in the nextflow project directory

To improve data processing and simplify paths within our sample sheets, we symlink our FASTQ data to the `./raw_data/` directory.
Important: using symlinks avoids duplicating files and conserves storage.

Example commands:
```
# Create a symlink for a single file
ln -sf /path/to/file ./raw_data/

# Create symlinks for all files in a directory using a wildcard
ln -s /path/to/dir/* ./raw_data/
```

### Step 2) Create a config file

**If you cloned the GitHub repo, this will already be created.**

Create a new file named nextflow.config in the top-level project directory with the following content:

```
singularity.enabled = true
singularity.autoMounts = true
process.executor = 'slurm'
```

**Troubleshooting:** If you have trouble with singularity containers, try specifying the input directory with the --bind or -B flag.
More information: [Singularity Bind Paths](https://docs.sylabs.io/guides/3.0/user-guide/bind_paths_and_mounts.html)

### Step 3) Create and edit the sample sheet

**If you cloned the GitHub repo, you will have an example sample sheet you can edit.**

ATAC-seq requires a **samplesheet.csv** with the following minimum columns:

Column | Description
-- | --
sample | The sample identifier is the same when you have multiple biological replicates from the same experimental group, just increment the replicate identifier appropriately.
fastq_1 | Path to R1 FASTQ
fastq_2 | Path to R2 FASTQ
replicate | Number. Biological replicates have unique numbers. Technical replicates (to be merged) will have the same numbers. The first replicate value for any given experimental group must be 1. If you don’t have replicates you can set the replicate value to 1 for all of your samples.
control | Optional control sample for differential peak calling
control_replicate | Optional control replicate for differential peak calling

**Example _without_ Control:**
```
sample,fastq_1,fastq_2,replicate
TREATMENT,AEG588A4_S4_L003_R1_001.fastq.gz,,1
TREATMENT,AEG588A5_S5_L003_R1_001.fastq.gz,,2
TREATMENT,AEG588A6_S6_L003_R1_001.fastq.gz,,3
```

**Example _with_ control:**
```
sample,fastq_1,fastq_2,replicate,control,control_replicate
CONTROL,AEG588A1_S1_L002_R1_001.fastq.gz,AEG588A1_S1_L002_R2_001.fastq.gz,1,,
CONTROL,AEG588A2_S2_L002_R1_001.fastq.gz,AEG588A2_S2_L002_R2_001.fastq.gz,2,,
CONTROL,AEG588A3_S3_L002_R1_001.fastq.gz,AEG588A3_S3_L002_R2_001.fastq.gz,3,,
TREATMENT,AEG588A4_S4_L003_R1_001.fastq.gz,,1,CONTROL,1
TREATMENT,AEG588A5_S5_L003_R1_001.fastq.gz,,2,CONTROL,2
TREATMENT,AEG588A6_S6_L003_R1_001.fastq.gz,,3,CONTROL,3
TREATMENT,AEG588A6_S6_L004_R1_001.fastq.gz,,3,CONTROL,3
```

**Automated Sample Sheet Generation**
NEEDS WORK.

## Running the Pipeline

You can run the pipeline via a Slurm submission script or on the command line using a tmux session.

### Method 1. Using a params.yaml file Recommended
#### Step 1) Create the params.yaml file

- **Using the Launch Pipeline Tool (Recommended)**
Use the nf-core/atacseq Launch Pipeline Tool
 to download params.yaml with your parameters.

- **Manual Method**
Example params.yaml:
```
input: './samplesheet.csv'
outdir: './results/'
fasta: '/global/projects/mccbnfolab/refGenomes/mouse/ucsc_mm10_assembly/fasta/mm10.fa'
gtf: '/global/projects/mccbnfolab/refGenomes/mouse/ucsc_mm10_assembly/genes/mm10.ncbiRefSeq.gtf'
save_reference: true
aligner: 'chromap'
keep_dups: true
keep_mito: false
mito_name: 'chrM'
read_length: 75
```

#### Step 2) Run the NextFlow command in tmux
```
nextflow run nf-core/atacseq -profile singularity -resume -params-file nf-params.yaml
```

**Tmux commands:**
```
tmux new -s nextflow_run
# (Optional) Start SLURM interactive session
srun --cpus-per-task 1 --mem 4G --pty bash
# Source your command script
source command_use-params.sh
# Detach: Ctrl + B, then D
# Reattach: tmux attach -t nextflow_run
```

### Method 2. Including parameters on the command line
Example of generating a reference genome index:

```bash
GEN_FA=/path/to/genome.fa
nextflow run nf-core/atacseq \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --save_reference \
  -profile singularity
```

Example of using existing reference genome:

```bash
GEN_FA=/path/to/genome.fa
BWA_IND=/path/to/bwa/index/
nextflow run nf-core/atacseq \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --bwa_index $BWA_IND \
  --profile singularity
```

## Appendix
### Reference Genome Index Generation
Generate BWA index once, then reuse for future runs:

```bash
GEN_FA=/path/to/genome.fa
nextflow run nf-core/atacseq \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --save_reference \
  -profile singularity
```

Move the index to a central reference directory on cardinal for future use:

```
/global/projects/mccbnfolab/refGenomes/
```

### Existing Reference Genome Usage
Point Nextflow to existing BWA or Bowtie2 indexes:

```bash
GEN_FA=/path/to/genome.fa
BWA_IND=/path/to/bwa/index/
nextflow run nf-core/atacseq \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --bwa_index $BWA_IND \
  --profile singularity
```

### Genomes that have already been compiled
- Human (GRCh38p14) on cardinal: `/global/projects/mccbnfolab/refGenomes/GRCh38p14_relase48`
- Mouse (mm10) on cardinal: `/global/projects/mccbnfolab/refGenomes/mouse/ucsc_mm10_assembly/`

## Important Notes & FAQs

- Always set reference paths specific to your organism.
- If a job is prematurely terminated:
    - Store Nextflow commands in a bash script.
    - Use the -resume argument to continue from incomplete tasks.

***
