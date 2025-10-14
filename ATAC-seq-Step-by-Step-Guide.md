# ATAC-seq Step by Step Guide

## Table of Contents

- [Introduction](#introduction)
- [Pipeline Source and Version](#pipeline-source-and-version)
- [Preparing Your Environment](#preparing-your-environment)
- [Project Directory Setup](#project-directory-setup)
- [Preparing Your Data](#preparing-your-data)
  - [Step 1) Make raw data available in the nextflow project directory](#step-1-make-raw-data-available-in-the-nextflow-project-directory)
  - [Step 2) Create a config file](#step-2-create-a-config-file)
  - [Step 3) Create and Edit the sample sheet](#step-3-create-and-edit-the-sample-sheet)
- [Running the Pipeline](#running-the-pipeline)
  - [Method 1. Using a params.json file **Recommended Method**](#method-1-using-a-params-json-file-recommended-method)
    - [Step 1) Create the params.json file](#step-1-create-the-params-json-file)
    - [Step 2) Run the NextFlow command in tmux](#step-2-run-the-nextflow-command-in-tmux)
  - [Method 2. Including parameters on the command line](#method-2-including-parameters-on-the-command-line)
- [Appendix of Helpful Information](#appendix-of-helpful-information)
  - [Reference Genome Index Generation](#reference-genome-index-generation)
  - [Existing Reference Genome Usage](#existing-reference-genome-usage)
  - [Genomes that have already been compiled](#genomes-that-have-already-been-compiled)
- [Important Notes & FAQs](#important-notes-&-faqs)

---

## Introduction

This document provides a standardized procedure for setting up and running the `nf-core/atacseq` pipeline on the `apollo.hprc.vcu.edu` server.

### Pipeline Source and Version

`nf-core/atacseq` ([Latest stable release](https://nf-co.re/atacseq/2.1.2))  
`BISR Template Repo` [VCU-Bioinformatics-Core/nf-core-atacseq](https://github.com/VCU-Bioinformatics-Core/nf-core-atacseq)

---

## Preparing Your Environment

- Install `nextflow v24.10.3` (or later) (temporary step, see Note 2):

    - Install in your home directory using the instructions listed [here](https://www.nextflow.io/docs/latest/install.html#requirements)

    - *Note 1:* nextflow requires Bash 3.2 (or later) and Java 17 (or later, up to 23), which are already installed on Apollo.

    - *Note 2:* Once nextflow is installed system-wide on the cluster this will not be necessary.

- The following modules must be loaded if you are running nf-core from the command line. Otherwise, these commands can be loaded in the bash or slurm script:

```bash
module load java/17.0.2
module load singularity/4.0.1
```

## Project Directory Setup

To get your project started, follow one of the methods below to set up your Nextflow working directory.

## Using the GitHub Template Repository

BISR has a template GitHub repository you can utilize to set up your project directory, or you can follow the instructions below to set up manually without GitHub.

- Navigate to the BIST GitHub organization [VCU-Bioinformatics-Core](https://github.com/VCU-Bioinformatics-Core)
- Create a new GitHub repository for your project, and select the BISR template project from the template drop-down menu ([VCU-Bioinformatics-Core/nf-core-atacseq](https://github.com/VCU-Bioinformatics-Core/nf-core-atacseq)
)
- Give your new project a different name and clone the repository you just created to Apollo.

This will be your top-level project directory.
Follow the instructions in "Preparing Your Data" section to update the repository for your project.

## Manual Project Directory Setup

Create a top-level Nextflow directory for your project with a unique name. All input and output files will be stored here.

Each Nextflow project directory must contain the following elements before executing:

- raw_data/ — a subdirectory with symlinks to all original raw FASTQ files that will be processed
- nextflow.config — a configuration file for Nextflow (see [Create a config file](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/RNA-seq-Step-by-Step-Guide/_edit#step-2-create-a-config-file)
)
- samplesheet.csv — a sample sheet listing all the samples and their corresponding FASTQ files (see [Create a sample sheet](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/RNA-seq-Step-by-Step-Guide/_edit#step-3-create-and-edit-the-sample-sheet)
)

Optional elements:
- nf-params.json — a parameter specification file that can be used instead of including them in the Nextflow run command.
- command.sh — a bash or slurm script that contains the Nextflow run command, and parameters if no params.json file is specified.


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
sample | Unique sample identifier
fastq_1 | Path to R1 FASTQ
fastq_2 | Path to R2 FASTQ
single_end | TRUE or FALSE (ATAC-seq requires paired-end → FALSE)
replicate | Optional replicate number
control | Optional control sample for differential peak calling

**Example:**
```
sample,fastq_1,fastq_2,single_end,replicate,control
WT_REP1,./raw_data/WT_REP1_R1.fastq.gz,./raw_data/WT_REP1_R2.fastq.gz,FALSE,1,
WT_REP2,./raw_data/WT_REP2_R1.fastq.gz,./raw_data/WT_REP2_R2.fastq.gz,FALSE,2,
MUT_REP1,./raw_data/MUT_REP1_R1.fastq.gz,./raw_data/MUT_REP1_R2.fastq.gz,FALSE,1,WT_REP1
MUT_REP2,./raw_data/MUT_REP2_R1.fastq.gz,./raw_data/MUT_REP2_R2.fastq.gz,FALSE,2,WT_REP2
```

**Automated Sample Sheet Generation**
```SUFFIX_FWD=_R1.fastq.gz
SUFFIX_REV=_R2.fastq.gz
echo "sample,fastq_1,fastq_2,single_end,replicate,control" > samplesheet.csv

for file in ./raw_data/*${SUFFIX_FWD}; do
    sample_name=$(basename "$file" ${SUFFIX_FWD})
    read1_file="$PWD/raw_data/${sample_name}${SUFFIX_FWD}"
    read2_file="$PWD/raw_data/${sample_name}${SUFFIX_REV}"
    echo "${sample_name},${read1_file},${read2_file},FALSE,1," >> samplesheet.csv
done
```

## Running the Pipeline

You can run the pipeline via a Slurm submission script or on the command line using a tmux session.

### Method 1. Using a params.json file Recommended Method
#### Step 1) Create the params.json file

- **Using the Launch Pipeline Tool (Recommended)**
Use the nf-core/atacseq Launch Pipeline Tool
 to download nf-params.json with your parameters.

- **Manual Method**
Example nf-params.json:
{
  "input": "samplesheet.csv",
  "fasta": "/path/to/genome.fa",
  "bwa_index": "/path/to/bwa/index/",
  "macs2_genome_size": "2.7e9",
  "outdir": "./results",
  "email": "you@vcu.edu",
  "save_reference": true
}

#### Step 2) Run the NextFlow command in tmux
```
nextflow run nf-core/atacseq -r 2.1.2 -profile singularity -resume -params-file nf-params.json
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
nextflow run nf-core/atacseq -r 2.1.2 \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --save_reference \
  -profile singularity
```

Example of using existing reference genome:

```bash
GEN_FA=/path/to/genome.fa
BWA_IND=/path/to/bwa/index/
nextflow run nf-core/atacseq -r 2.1.2 \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --bwa_index $BWA_IND \
  --profile singularity
```

### Appendix of Helpful Information
#### Reference Genome Index Generation
Generate BWA index once, then reuse for future runs:

```bash
GEN_FA=/path/to/genome.fa
nextflow run nf-core/atacseq -r 2.1.2 \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --save_reference \
  -profile singularity
```

Move the index to a central reference directory for future use:

```
/lustre/home/mccbnfolab/ref_genomes/nextflow/
```

#### Existing Reference Genome Usage
Point Nextflow to existing BWA or Bowtie2 indexes:

```bash
GEN_FA=/path/to/genome.fa
BWA_IND=/path/to/bwa/index/
nextflow run nf-core/atacseq -r 2.1.2 \
  --input samplesheet.csv \
  --fasta $GEN_FA \
  --bwa_index $BWA_IND \
  --profile singularity
```

#### Genomes that have already been compiled
- Human (pending)
- Mouse (GRCm39)
  - Stored at: `/lustre/home/mccbnfolab/ref_genomes/nextflow/mouse/GRCm39_index`

#### Important Notes & FAQs

- Always set reference paths specific to your organism.
- If a job is prematurely terminated:
    - Store Nextflow commands in a bash script.
    - Use the -resume argument to continue from incomplete tasks.
- ATAC-seq requires paired-end FASTQ files — single-end is not supported.



















































