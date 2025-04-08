# RNA-seq Step by Step Guide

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
    - [Method 1. Using a params.json file \*\*Recommended Method\*\*](#method-1-using-a-params-json-file-recommended-method)
      - [Step 1) Create the params.json file](#step-1-create-the-params-json-file)
      - [Step 2) Run the NextFlow command in tmux](#step-2-run-the-nextflow-command-in-tmux)
    - [Method 2. Including parameters on the command line](#method-2-including-parameters-on-the-command-line)
  - [Appendix of Helpful Information](#appendix-of-helpful-information)
    - [Reference Genome Index Generation](#reference-genome-index-generation)
    - [Existing Reference Genome Usage](#existing-reference-genome-usage)
    - [Genomes that have already been compiled](#genomes-that-have-already-been-compiled)
  - [Important Notes & FAQs](#important-notes-&-faqs)

## Introduction
This document provides a standardized procedure for setting up and running the `nf-core/rnaseq` on the `apollo.hprc.vcu.edu server`.

### Pipeline Source and Version
`nf-core/rnaseq` (Latest stable release is [Version 3.18.0](https://nf-co.re/rnaseq/3.18.0/))<br>
`BISR Template Repo` [VCU-Bioinformatics-Core/nf-core-rnaseq](https://github.com/VCU-Bioinformatics-Core/nf-core-rnaseq)

## Preparing Your Environment
- Install `nextflow v24.10.3` (or later) (temporary step, see Note 2): 
  - Install in your home directory using the instructions listed [here](https://www.nextflow.io/docs/latest/install.html#requirements)
  - *Note 1:* nextflow requires Bash 3.2 (or later) and Java 17 (or later, up to 23), which are already installed on Apollo.
  - *Note 2:* Once nextflow is installed system-wide on the cluster this will not be necessary.
- The following modules must be loaded if you are running nf-core from the command line. Otherwise, these commands can be loaded in the bash or slurm script: 
```
module load java/17.0.2
module load singularity/4.0.1
```
<!--module load nextflow/24.10.2.5932 # (when installed on Apollo)-->

## Project Directory Setup
To get your project started, follow one of the methods below to set up your Nextflow working directory.

### Using the GitHub Template Repository
BISR has a template GitHub repository you can utilize to set up your project directory, or you can follow the instructions below to set up manually without GitHub. To use the GitHub template do the following:

- Navigate to the BIST GitHub organization [VCU-Bioinformatics-Core](https://github.com/VCU-Bioinformatics-Core)
- Create a new GitHub repository for your project, and select the BISR template project from the template drop-down menu ([VCU-Bioinformatics-Core/nf-core-rnaseq](https://github.com/VCU-Bioinformatics-Core/nf-core-rnaseq))
- Give your new project a different name and clone the repository you just created to Apollo.  This will be your top level project directory.
- Follow the instructions in "Prepare Your Data" section to update the repository for your project.

### Manual Project Directory Setup
Create a top level Nextflow directory for your project with a unique name. All input and output files will be be stored here.

Each Nextflow project directory must contain the following elements before executing: 
 - **raw_data/** - a subdirectory with symlinks to all original raw fastq files that will be processed
 - **nextflow.config** - a configuration file for Nextflow (For details check out the [Create a config file](#step-2-create-a-config-file) section)
 - **samplesheet.csv** - a sample sheet listing all the samples and their corresponding fastq files (For details check out the [Create a sample sheet](#step-3-create-and-edit-the-sample-sheet) section)

Optional elements:
 - **nf-params.json** - a parameter specification file that can be used instead of including them in the Nextflow run command.
 - **command.sh** - a bash or slurm script that contains the Nextflow run command, and parameters if no params.yaml file is specified.


##  Preparing Your Data

### Step 1) Make raw data available in the nextflow project directory

To improve data processing and simplify paths within our sample sheets we symlink our fastq data to the `./raw_data/` directory. *Important: using symlinks avoids duplicating files and conserves storage.*

For a brief tutorial on using and creating Symbolic Links in Linux review this [Wiki How Tutorial](https://www.wikihow.com/Linux-How-to-Symlink).

Some example commands are below, but these may not work for every circumstance:

```
# Create a symlink for a single file
ln -sf /path/to/file ./raw_data/

# Create symlinks for all files in a directory using a wildcard (note: directory must not be nested)
ln -s /path/to/dir/* ./raw_data/
```
<!--
# Create symlinks for fastq files spread-out within a nested directory
# nextflow requires files to be within a single level directory, to accomplish
# this you can use the find command below. Note: This assumes that only fastq
# files are located within /path/to/dir/:
find /path/to/dir/ -type f (-mindepth n) -exec ln -s {} ./raw_data/ \;
-->


### Step 2) Create a config file
\*\* **If you cloned the GitHub repo this will already be created and you can skip to Step 3.** \*\*

The config file informs Nextflow to implement singularity containers, mount the input directory to singularity, and execute everything through Slurm. By default, the outputs will be under the directory specified by Nextflow. 

Create a new file named `nextflow.config` in the top-level project directory that has the following content:

```
singularity.enabled = true
singularity.autoMounts = true
process.executor = 'slurm'
```

Alternatively, you can download from our repository [HERE](https://github.com/VCU-Bioinformatics-Core/nf-core-rnaseq/blob/main/nextflow.config).

**Troubleshooting:** If you have trouble with singularity containers, try specifying the input directory with the `--bind` or `-B` flag. For more information please visit [here](https://docs.sylabs.io/guides/3.0/user-guide/bind_paths_and_mounts.html).

### Step 3) Create and edit the sample sheet
\*\* **If you cloned the GitHub repo you will have an example sample sheet you can edit.** \*\*

To run this pipeline Nextflow requires a sample sheet. For each BISR project we recommend using the generic name `samplesheet.csv`, however, you can choose a different name and edit the run command accordingly. The sample sheet must be formatted to meet the nf-core team [requirements](https://nf-co.re/rnaseq/3.17.0/docs/usage/#full-samplesheet). We also listed the minimum requirements below with examples using both **paired-end** and **single-end** data:

**Minimum Requirements**
- Comma separate file (.csv) with the name `samplesheet.csv` 
- Must contain the following four columns:
  - **sample** - Unique sample identifier. Rows with the same sample identifier are considered technical replicates and merged automatically.
  - **fastq_1** - Full path to the forward read. File has to be gzipped and have the extension `.fastq.gz` or `.fq.gz`
  - **fastq_2** - Full path to the reverse read. File has to be gzipped and have the extension `.fastq.gz` or `.fq.gz`. Note: This column is left blank for single-end data
  - **strandedness** - Sample strand-specificity. Must be one of `unstranded`, `forward`, `reverse` or `auto`. If strandedness is set to auto, the pipeline will sub-sample the input FastQ files to 1 million reads, use Salmon Quant to automatically infer the strandedness, and propagate this information through the rest of the pipeline (see [link](https://nf-co.re/rnaseq/3.17.0/docs/usage/#strandedness-prediction) for more details).

\*\* **Attention: It is recommended that you obtain all of this information from the PI before beginning the analysis** \*\*

**Paired-End Example**
```
sample,fastq_1,fastq_2,strandedness
CONTROL_REP1,./raw_data/AEG588A1_S1_L002_R1_001.fastq.gz,./raw_data/AEG588A1_S1_L002_R2_001.fastq.gz,forward
CONTROL_REP2,./raw_data/AEG588A2_S2_L002_R1_001.fastq.gz,./raw_data/AEG588A2_S2_L002_R2_001.fastq.gz,forward
CONTROL_REP3,./raw_data/AEG588A3_S3_L002_R1_001.fastq.gz,./raw_data/AEG588A3_S3_L002_R2_001.fastq.gz,forward
```

**Single-End Example**
```
sample,fastq_1,fastq_2,strandedness
TREATMENT_REP1,./raw_data/AEG588A4_S4_L003_R1_001.fastq.gz,,reverse
TREATMENT_REP2,./raw_data/AEG588A5_S5_L003_R1_001.fastq.gz,,reverse
TREATMENT_REP3,./raw_data/AEG588A6_S6_L003_R1_001.fastq.gz,,reverse
```

**Automated Sample Sheet Generation**

If you have a lot of samples, you may consider using bash scripting to automatically generate your sample sheet.  Below is some example code that you can modify to work with your data and directory structure.

Example of a for loop to generate the sample sheet from the `./raw_data/` symlinks is found below where `SUFFIX_FWD` is the suffix for the forward  read (i.e. _R1.fastq.gz) and `SUFFIX_REV` is the suffix for the reverse read (i.e. _R2.fastq.gz)

**Paired-End Data Example of for loop**
```
SUFFIX_FWD=_R1.fastq.gz
SUFFIX_REV=_R2.fastq.gz
echo "sample,fastq_1,fastq_2,strandedness" > samplesheet.csv
for file in ./raw_data/*${SUFFIX_FWD}; do

    # Extract the sample name by removing ${SUFFIX_FWD}' from the file name
    sample_name=$(basename "$file" ${SUFFIX_FWD})

    # Define the Read 1 and Read 2 file paths
    read1_file="$PWD/raw_data/${sample_name}${SUFFIX_FWD}"
    read2_file="$PWD/raw_data/${sample_name}${SUFFIX_REV}"

    # Append the sample info to the sheet with strandedness set to "auto"
    echo "${sample_name},${read1_file},${read2_file},auto" >> samplesheet.csv

done
```

**Single-End Data Example of for loop**
```
SUFFIX_FWD=_R1.fastq.gz
echo "sample,fastq_1,fastq_2,strandedness" > samplesheet.csv
for file in ./raw_data/*${SUFFIX_FWD}; do

    # Extract the sample name by removing ${SUFFIX_FWD}' from the file name
    sample_name=$(basename "$file" ${SUFFIX_FWD})

    # Define the Read 1 and Read 2 file paths
    read1_file="$PWD/raw_data/${sample_name}${SUFFIX_FWD}"

    # Append the sample info to the sheet with strandedness set to "auto"
    echo "${sample_name},${read1_file},,auto" >> samplesheet.csv

done
```
	
## Running the Pipeline

This pipeline can be run through a Slurm submission script, or on the command line using a tmux session.  We recommend a tmux session and provide those instructions below. In either case you will need to create a command.sh script that contains your Nextflow command and its parameters (examples provided in the template repo), or create a params.json file to pass to the Nextflow command.

<a id="method-1-using-a-params-json-file"></a>
### Method 1. Using a params.json file \*\*Recommended Method\*\*
<a id="step-1-create-a-params-json-file"></a>
#### Step 1) Create the params.json file
First the json file has to be created. There are 2 ways to do this:

- **Using the Launch Pipeline Tool** \*\*Recommended\*\*
  - Use the nf-core/rnaseq [Launch Pipeline](https://nf-co.re/rnaseq/3.18.0/parameters/) tool to enter in all your parameters and download a params.json file to use in your project.
  - Click the green **Launch version x.xx.xx** button then fill out all applicable fields for your analysis.
  - \**Recommendations and Clarifications:**
      - `name`: recommend leaving blank. Including a value will require you to change this every time you need to resume the pipeline.
      - `profile`: set to "singularity"
      - `resume`: set to TRUE
      - `input`: the location of your samplesheet.csv
      - `work-dir`: the directory where all the temporary files will be stored.  Should be cleaned out after each run to conserve space.
      - `output`: the path to the directory where all the final results and output files will be stored.
  - When finished, click "Launch" and download the nf-params.json file

- **Manual Method**
  - Review the required and available parameters on the nf-core/rnaseq [parameters page](https://nf-co.re/rnaseq/3.18.0/parameters/).
  - Edit the `nf-params.json` file to include the parameters needed for your analysis, or create this file from scratch if you did not clone the template repository.

#### Step 2) Run the NextFlow command in tmux
The Nextflow command that uses the params.json file is listed below, however, we this is saved in the command_use-params.sh script in the template repo, so you just have to source that script to run.

```nextflow run nf-core/rnaseq -r 3.18.0 -profile singularity -resume -params-file nf-params.json```

- **Running the pipeline interactively in `tmux`**
  - To facilitate interactivity, we will utilize tmux in the following steps. This is optional and may be skipped for subsequent runs.
  - *Helpful Tip*: by default tmux does not allow you to scroll back up the screen. Use the following commands while in a tmux session to allow scrolling: type `Ctrl-b`, then type `:set -g mouse on`

  - Start a tmux session
```bash
tmux new -s nexflow_run
```

  - *Start a SLURM interactive session (optional)*
```bash
srun --cpus-per-task 1 --mem 4G --pty bash
```

  - Source the command bash script
```
source command_use-params.sh
```

  - To detach from tmux: Press Ctrl + B, then D.

  - To reattach to tmux
```bash
tmux attach -t nexflow_run
```


### Method 2. Including parameters on the command line
If prefered, you can also profive all parameters to Nextflow directly in the nextflow command. For a quick start, BISR has provided two versions of this in command.sh scripts in the GitHub template repository.  Example of using these scripts is shown below. One example is provided for generating a reference genome index from scratch, and the other points to an existing reference genome index.

\*\* It is recommended these are run in a tmux session as described above, or submitted to Slurm. \*\*

- The [first](https://github.com/VCU-Bioinformatics-Core/nf-core-rnaseq/blob/main/command_save_ref.sh) is to generate and save a new reference genome index for STAR, Salmon, and RSEM. 
```bash
source command_save_ref.sh
```

- The [second](https://github.com/VCU-Bioinformatics-Core/nf-core-rnaseq/blob/main/command_load_ref.sh) is used when loading a previously built reference genome.
```bash
source command_load_ref.sh
```

## Appendix of Helpful Information

### Reference Genome Index Generation
To save space it is recommended reference genomes be indexed ONCE and then all future runs should point to the pre-generated index.  

- **Generate new genome index:** If your reference index has not been generated yet, make sure to use the `--save_reference` option so the index is saved with the output. Example:
```
GTF_FILE=/path/to/gtf
GEN_FA=/path/to/FASTA/genome
nextflow run nf-core/rnaseq -r 3.18.0 --input samplesheet.csv --outdir ./output --gtf $GTF_FILE --fasta $GEN_FA --save_reference -profile singularity
```
- Once generated, move the index with appropriate versioning information to the BISR reference genome library directory for future use: `/lustre/home/mccbnfolab/ref_genomes/nextflow/`

### Existing Reference Genome Usage

- **Point Nextflow to existing indexes:** If your reference index has already been compiled, then use the appropriate options to direct Nextflow to these pre-generated index files **in addition** to the GTF and Fasta files. If the GTF and fastq files are from GENCODE, this flag also needs to be specified. **Note: the indexes must have been generated from the provided GTF and fasta file, you cannot mix and match.**

Example:

```
GTF_FILE=/path/to/gtf
GEN_FA=/path/to/FASTA/genome
STAR_IND=/path/to/prebuilt/index/star/
SALMON_IND=/path/to/prebuilt/index/salmon/
nextflow run nf-core/rnaseq -r 3.18.0 --input samplesheet.csv --outdir ./output --fasta $GEN_FA --gtf $GTF_FILE --star_index $STAR_IND --salmon_index $SALMON_IND --profile singularity --gencode
```

### Genomes that have already been compiled
 - Human (pending)
 - Mouse (GRCm39)
   - Stored at: `/lustre/home/mccbnfolab/ref_genomes/nextflow/mouse/GRCm39_index`
   - Requires the use of the `--gencode` flag as this uses a gencode GTF file




## Important Notes & FAQs
 - **Attention: Please make sure to set reference paths to your specific organism**
 - What do I do if my job is prematurely terminated? We recommend storing the nextflow commands within a bash script. When your processing is interrupted nextflow contains a `-resume` argument that will direct nextflow to process tasks that have not been completed successfully