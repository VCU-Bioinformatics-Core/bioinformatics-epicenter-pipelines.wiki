# Single-Cell RNA-seq Step-by-Step Guide

## Table of Contents
- [Introduction](#introduction)
- [Preparing Your Environment](#preparing-your-environment)
- [Project Directory Setup](#project-directory-setup)
- [Preparing Your Data](#preparing-your-data)
- [Running the Pipeline](#running-the-pipeline)
- [Important Notes & FAQs](#important-notes--faqs)

## Introduction

This document serves as a guide for setup and execution of the **nf-core/scrnaseq** pipeline on the `apollo.hprc.vcu.edu` and `cardinal.som.vcu.edu` servers.

**nf-core/scrnaseq** (Latest stable release is [Version 4.0.0](https://nf-co.re/scrnaseq/4.0.0/))

**BISR Template Repo:** [VCU-Bioinformatics-Core/nf-core-scrnaseq](https://github.com/VCU-Bioinformatics-Core/nf-core-scrnaseq)

## Preparing Your Environment

### Installation:
- Install nextflow v24.10.3 (or later) in your home directory using the instructions listed [here](https://www.nextflow.io/docs/latest/install.html#requirements)
- Nextflow requires Bash 3.2 (or later) and Java 17 (or later, up to 23), which are already installed on VCU Apollo Server.
- This step will not be necessary once the latest version of Nextflow is installed globally on the apollo cluster.

### Load Required Modules
The following modules must be loaded if you are running nextflow pipeline from the command line. Alternatively, these commands can be added in the bash or slurm job script:

for VCU HPRC:
```bash
module load java/17.0.2
module load singularity/4.0.1
```

for `cardinal.som.vcu.edu`
```bash
spack load nextflow@25.04.0
spack load openjdk@17.0.11_9
spack load miniforge3@24.3.0-0
```

## Project Directory Setup

To get your project started, follow one of the methods below to set up your Nextflow working directory.

### Method 1: Using GitHub Template (Recommended)

BISR has a template GitHub repository you can utilize to set up your project directory:

1. Navigate to the BISR GitHub organization [VCU-Bioinformatics-Core](https://github.com/VCU-Bioinformatics-Core)
2. Create a new GitHub repository for your project, and select the BISR template project from the template drop-down menu ([VCU-Bioinformatics-Core/nf-core-scrnaseq](https://github.com/VCU-Bioinformatics-Core/nf-core-scrnaseq))
3. Provide a unique name for your project and clone that repository to Apollo. This will be your top level project directory. Follow the instructions in `Prepare Your Data` section to update the repository for your project.

### Method 2: Manual Setup

Create a top level directory for your project with a unique name. All input and output files will be stored here. Each project directory must contain the following elements before executing:

**Required elements:**
- `raw_data_symlinks/` - a subdirectory with symlinks to all original raw `fastq.gz` files.
- `nextflow.config` - a configuration file for Nextflow execution (For details check out the [Create a config file](#step-2-create-a-config-file) section).
- `samplesheet.csv` - a sample sheet listing all the samples and their corresponding fastq files (For details check out the [Create a sample sheet](#step-3-create-and-edit-the-sample-sheet) section)

**Optional elements:**
- `nf-params.json` - a parameter specification file that can be used instead of providing a long list of command line arguments with the Nextflow run command.
- `command.sh` - a bash or Slurm job script that contains the Nextflow run command, and parameters if no params.json file is specified.

## Preparing Your Data

### Step 1: Symlink Your FastQ Data

To improve data processing and simplify paths within our sample sheets we symlink our fastq data to the `./raw_data/` directory. **Important:** using symlinks avoids duplicating files and conserves storage.

For a brief tutorial on using and creating Symbolic Links in Linux review this [Wiki How Tutorial](https://www.wikihow.com/Linux-How-to-Symlink).

Some example commands are below, but these may not work for every circumstance:

```bash
# Create a symlink for a single file
ln -sf /path/to/file ./raw_data/

# Create symlinks for all files in a directory using a wildcard (note: directory must not be nested)
ln -s /path/to/dir/* ./raw_data/
```

### Step 2: Create a Config File

**If you cloned the GitHub repo this will already be created and you can skip to Step 3.**

The config file informs Nextflow to implement singularity containers, mount the input directory to singularity, and execute everything through Slurm. By default, the outputs will be under the directory specified by Nextflow.

Create a new file named `nextflow.config` in the top-level project directory that has the following content:

```nextflow
singularity.enabled = true
singularity.autoMounts = true
process.executor = 'slurm'
```

Alternatively, you can download from our repository [HERE](https://github.com/VCU-Bioinformatics-Core/nf-core-scrnaseq/blob/main/nextflow.config).

**Troubleshooting:** If you have trouble with singularity containers, try specifying the input directory with the `--bind` or `-B` flag. For more information please visit [here](https://docs.sylabs.io/guides/3.0/user-guide/bind_paths_and_mounts.html).

### Step 3: Create and Edit the Sample Sheet

**If you cloned the GitHub repo you will have an example sample sheet you can edit.**

To run this pipeline Nextflow requires a sample sheet. For each BISR project we recommend using the generic name `samplesheet.csv`, however, you can choose a different name and edit the run command accordingly. The sample sheet must be formatted to meet the [nf-core/scrnaseq requirements](https://nf-co.re/scrnaseq/2.6.0/docs/usage/).

#### 10X Genomics Example `samplesheet.csv`

```csv
sample,fastq_1,fastq_2
PBMC_1,/path/to/raw_data/PBMC_1_S1_L001_R1_001.fastq.gz,/path/to/raw_data/PBMC_1_S1_L001_R2_001.fastq.gz
PBMC_1,/path/to/raw_data/PBMC_1_S1_L002_R1_001.fastq.gz,/path/to/raw_data/PBMC_1_S1_L002_R2_001.fastq.gz
PBMC_2,/path/to/raw_data/PBMC_2_S2_L001_R1_001.fastq.gz,/path/to/raw_data/PBMC_2_S2_L001_R2_001.fastq.gz
PBMC_2,/path/to/raw_data/PBMC_2_S2_L002_R1_001.fastq.gz,/path/to/raw_data/PBMC_2_S2_L002_R2_001.fastq.gz
```

#### Full samplesheet 

- Required format: Comma separated file (`.csv`)
- Must contain the first three columns to match those defined in the table below:

| Column           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sample`         | Required. Unique sample name. This entry will be identical for multiple sequencing libraries/runs from the same sample. Spaces in sample names are automatically converted to underscores (`_`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `fastq_1`        | Required. Full path to the forward read. File has to be gzipped and have the extension `.fastq.gz` or `.fq.gz`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `fastq_2`        | Required. Full path to the reverse read. File has to be gzipped and have the extension `.fastq.gz` or `.fq.gz`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `expected_cells` | Optional. Expected number of cells for the sample. Must be an integer. If multiple rows are provided for the same sample, this must be the same number for all rows, i.e. the total number of expected cells for the sample. This parameter is currently supported by [Salmon Alevin](https://salmon.readthedocs.io/en/latest/alevin.html#expectcells), [STARsolo](https://github.com/alexdobin/STAR/blob/master/docs/STARsolo.md), [Cellranger](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger). Note that since cellranger v7, it is **not recommended** anymore to supply the `--expected-cells` parameter. |
| `seq_center`     | Optional. Sequencing center for the sample. If multiple rows are provided for the same sample, this must be the same string for all rows. Samples sequenced at different centers are considered different samples and must have different identifiers. Used for STARsolo BAM outputs only. Overrides `params.seq_center`.                                                                                                                                                                                                                                                                                                                                                 |
**Attention: No need to specify cells unless the total number of expected cells for the sample is lower than your expectation. If this is the case, It is recommended that you obtain expected cell counts from the PI before beginning the analysis**

#### Automated Sample Sheet Generation

If you have a lot of samples, you may consider using bash scripting to automatically generate your sample sheet. Below is some example code that you can modify to work with your data and directory structure. The BISR template contains the code to automatically generate sample sheets (`ss_generator.sh`).  Example code to generate the sample sheet is as follows:

```bash
#!/bin/bash
#SBATCH --job-name generate_samplesheet
#SBATCH --output ./generate_samplesheet."%j".out
#SBATCH --error ./generate_samplesheet."%j".err

SUFFIX_FWD=_R1_001.fastq.gz # suffix for the forward read
SUFFIX_REV=_R2_001.fastq.gz # # suffix for the reverse read
DEFAULT_CELLS=5000  # Set default expected cells - adjust as needed

echo "sample,fastq_1,fastq_2,expected_cells" > samplesheet.csv

for file in ./raw_data_symlinks/*${SUFFIX_FWD}; do
    # Extract the sample name by removing '${SUFFIX_FWD}' from the file name     
    sample_name=$(basename "$file" ${SUFFIX_FWD})

    # Define the Read 1 and Read 2 file paths
    read1_file="$PWD/raw_data_symlinks/${sample_name}${SUFFIX_FWD}"
    read2_file="$PWD/raw_data_symlinks/${sample_name}${SUFFIX_REV}"

    # Append the sample info to the sheet with default expected cells
    echo "${sample_name},${read1_file},${read2_file},${DEFAULT_CELLS}" >> samplesheet.csv
done
```

_Warning: the above script will only work with the recommended directory structure and execution inside the top level directory (nextflow project directory)._

### If using cellranger-multi

#### Automatic file name detection

The pipeline is able to automatically rename input FASTQ files to follow the
[naming convention by 10x](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/using/fastq-input):

```
[Sample Name]_S1_L00[Lane Number]_[Read Type]_001.fastq.gz
```

If your data already follows the expected naming convention, you can deactivate this behavior with `skip_cellranger_renaming`.

#### Sample sheet definition

If you are using cellranger-multi you have to add the column _feature_type_ to indicate which of the Feature Barcode Technology your data corresponds to:

| feature_type | description                            |
| ------------ | -------------------------------------- |
| `gex`        | Gene expression                        |
| `vdj`        | TCR/BCR profiling                      |
| `ab`         | Antibody profiling (feature barcoding) |
| `crispr`     | CRISPR capture                         |
| `cmo`        | Cell multiplexing oligos (CMO) tags    |
| `beam`       | _Currently not supported_              |

> More information on the Feature Barcode Technologies can be found here: https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-multi

**Beware of the following points:**

- It is important that you give the same sample name for the different feature barcode technologies data that correspond to the same and should be analysed together.
- The pipeline will **automatically** generate the cellranger multi config file based on the given data.
- When working with multiplexed data (FFPE or CMO), you'll need a **second samplesheet** relating the multiplexed samples to the corresponding "physical" sample (details below). The `sample` column in the main samplesheet refers to the "physical" sample that may contain multiple multiplexed samples.

An example samplesheet could look like this:

```csv
sample,fastq_1,fastq_2,feature_type,expected_cells
PBMC_10K,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc/fastqs/bcell/subsampled_sc5p_v2_hs_PBMC_10k_b_S1_L001_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc/fastqs/bcell/subsampled_sc5p_v2_hs_PBMC_10k_b_S1_L001_R2_001.fastq.gz,vdj,1000
PBMC_10K,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc/fastqs/5gex/5fb/subsampled_sc5p_v2_hs_PBMC_10k_5fb_S1_L001_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc/fastqs/5gex/5fb/subsampled_sc5p_v2_hs_PBMC_10k_5fb_S1_L001_R2_001.fastq.gz,ab,1000
PBMC_10K_CMO,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc_cmo/fastqs/gex_1/subsampled_SC3_v3_NextGem_DI_CellPlex_Human_PBMC_10K_1_gex_S2_L001_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc_cmo/fastqs/gex_1/subsampled_SC3_v3_NextGem_DI_CellPlex_Human_PBMC_10K_1_gex_S2_L001_R2_001.fastq.gz,gex,1000
PBMC_10K_CMO,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc_cmo/fastqs/cmo/subsampled_SC3_v3_NextGem_DI_CellPlex_Human_PBMC_10K_1_multiplexing_capture_S1_L001_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/10k_pbmc_cmo/fastqs/cmo/subsampled_SC3_v3_NextGem_DI_CellPlex_Human_PBMC_10K_1_multiplexing_capture_S1_L001_R2_001.fastq.gz,cmo,1000
PBMC_10K_CMV,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/5k_cmvpos_tcells/fastqs/gex_1/subsampled_5k_human_antiCMV_T_TBNK_connect_GEX_1_S1_L001_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/5k_cmvpos_tcells/fastqs/gex_1/subsampled_5k_human_antiCMV_T_TBNK_connect_GEX_1_S1_L001_R2_001.fastq.gz,gex,1000
PBMC_10K_CMV,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/5k_cmvpos_tcells/fastqs/ab/subsampled_5k_human_antiCMV_T_TBNK_connect_AB_S2_L004_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/5k_cmvpos_tcells/fastqs/ab/subsampled_5k_human_antiCMV_T_TBNK_connect_AB_S2_L004_R2_001.fastq.gz,ab,1000
PBMC_10K_CMV,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/5k_cmvpos_tcells/fastqs/vdj/subsampled_5k_human_antiCMV_T_TBNK_connect_VDJ_S1_L001_R1_001.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/5k_cmvpos_tcells/fastqs/vdj/subsampled_5k_human_antiCMV_T_TBNK_connect_VDJ_S1_L001_R2_001.fastq.gz,vdj,1000
4PLEX_HUMAN,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L001_R1_001.subsampled.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L001_R2_001.subsampled.fastq.gz,gex,
4PLEX_HUMAN,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L002_R1_001.subsampled.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L002_R2_001.subsampled.fastq.gz,gex,
4PLEX_HUMAN,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L003_R1_001.subsampled.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L003_R2_001.subsampled.fastq.gz,gex,
4PLEX_HUMAN,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L004_R1_001.subsampled.fastq.gz,https://raw.githubusercontent.com/nf-core/test-datasets/modules/data/genomics/homo_sapiens/10xgenomics/cellranger/4plex_scFFPE/4plex_human_liver_colorectal_ovarian_panc_scFFPE_multiplex_S1_L004_R2_001.subsampled.fastq.gz,gex,
```

#### Additional samplesheet for multiplexed samples

You must provide those via a CSV with the `--cellranger_multi_barcodes` parameter. The file should look like this:

```csv
sample,multiplexed_sample_id,probe_barcode_ids,cmo_ids,description
PBMC_10K_CMO,PBMC_10K_CMO_PBMCs_human_1,,CMO301,PBMCs_human_1
PBMC_10K_CMO,PBMC_10K_CMO_PBMCs_human_2,,CMO302,PBMCs_human_2
4PLEX_HUMAN,Liver_BC1,BC001,,Healthy liver dissociated using the Miltenyi FFPE Tissue Dissociation Kit
4PLEX_HUMAN,Ovarian_BC2,BC002,,Ovarian cancer dissociated using the Miltenyi FFPE Dissociation Kit
4PLEX_HUMAN,Colorectal_BC3,BC003,,Colorectal cancer dissociated using the Miltenyi FFPE Dissociation Kit
4PLEX_HUMAN,Pancreas_BC4,BC004,,Healthy pancreas dissociated using the Miltenyi FFPE Tissue Dissociation Kit
```

The `sample` column must match the corresponding entry in the main samplesheet.

#### Additional reference data

- Cellranger multi needs a reference for **GEX and VDJ analysis**. They are calculated on the fly given the reference
  files (`--fasta` and `--gtf`) provided, but users can also provide their own with: `--cellranger_index`
  and `--cellranger_vdj_index`, for GEX and VDJ, respectively.

  > When running cellranger multi, without any VDJ data, users can also skip VDJ automated ref building with: `--skip_cellrangermulti_vdjref`.

- When working with **FFPE data**, a prob set needs to be specified via `--gex_frna_probe_set`. This file is typically
  [provided by 10x](https://www.10xgenomics.com/support/software/cell-ranger/downloads#probe-set-downloads).

- When working with **Cell Multiplexing Oligos (CMOs)**, a reference file needs to be provided via `--gex_cmo_set`. The
  default reference file, as well as a description how to write a custom one, are [available from the 10x documentation](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-3p-multi#cmo-ref)

- When working with **Feature barcoding (antibody capture)**, a reference file needs to be provided via `--fb_reference`.
  It relates each "feature" to the corresponding barcode sequence. The structure of this file is described in
  the [cellranger documentation](https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/running-pipelines/cr-feature-bc-analysis#feature-ref)



## Running the Pipeline

This pipeline can be executed on the command line using a tmux session (recommended) or through a Slurm job (`command.sh`) script. In either case you will need to create a `YAML`/`JSON` file to specify parameters that are required to run the pipeline. The bash command script contains your Nextflow run command along with its parameters (examples provided in the template repo).

### Step 1: Create Parameter File

There are 2 ways to create `params.json` file: Using nf-core launch pipeline tool or manually adding desired parameters from the nf-core rnaseq usage section.

#### Using the Launch Pipeline Tool (**Recommended**)

1. Use the nf-core/scrnaseq [Launch Pipeline](https://nf-co.re/scrnaseq/4.0.0/parameters/) tool. Click the green `Launch version 4.0.0` button to specify desired parameters for your analysis.

2. **Recommendations and Clarifications:**
- **name**: recommend leaving blank. Including a value will require you to change this every time you need to resume the pipeline.
- **profile**: set to "singularity"
- **resume**: set to TRUE
- **input**: the location of your samplesheet.csv
- **work-dir**: the directory where all the temporary files will be stored. Should be cleaned out after each run to conserve space.
- **output**: the path to the directory where all the output files will be stored.
- **aligner**: choose from 'cellranger' , 'simpleaf' (default), 'star', or 'kallisto'
- **protocol**: specify the 10X chemistry version ('10XV1', '10XV2', '10XV3', '10XV4') or 'auto' for cellranger

3. When finished, click "Launch" and copy the generated parameters into a `params.json` file.

#### Manual Method

1. Review the required and available parameters on the nf-core/scrnaseq [parameters page](https://nf-co.re/scrnaseq/4.0.0/parameters/).
2. Edit the `nf-params.json` file to include the parameters needed for your analysis, or create this file from scratch if you did not clone the template repository.

### Step 2: Execute Pipeline

The Nextflow command that uses the params.json file is listed below, however, this is saved in the command_use-params.sh script in the template repo, so you just have to source that script to run.

```bash
nextflow run nf-core/scrnaseq -r 4.0.0 -profile singularity -resume -params-file nf-params.json
```

#### Running the pipeline interactively in `tmux`

To facilitate interactivity, we will utilize tmux in the following steps. This is optional and may be skipped for subsequent runs.

**Helpful Tip:** by default tmux does not allow you to scroll back up the screen. Use the following commands while in a tmux session to allow scrolling: type `Ctrl-b`, then type `:set -g mouse on`

1. **Start a tmux session**
   ```bash
   tmux new -s nextflow_run
   ```

2. **Start a SLURM interactive session (optional)**
   ```bash
   srun --cpus-per-task 1 --mem 4G --pty bash
   ```

3. **Source the command bash script**
   ```bash
   source command_use-params.sh
   ```

4. **To detach from tmux:** Press Ctrl + B, then D.

5. **To reattach to tmux**
   ```bash
   tmux attach -t nextflow_run
   ```

### Alternative: Direct Command Line Execution

If preferred, you can also provide all parameters to Nextflow directly in the nextflow command. For a quick start, BISR has provided example command scripts in the GitHub template repository.

**It is recommended these are run inside a tmux session and executed after a node is requested using `srun` (SLURM interactive session described above). Example commands for different scenarios are shown below. 
#### Run by generating a genome index:
```bash
nextflow run nf-core/scrnaseq -r 4.0.0 \
  --input samplesheet.csv \
  --outdir ./output \
  --fasta /path/to/genome.fa \
  --gtf /path/to/annotations.gtf \
  --aligner simpleaf \
  --protocol 10XV3 \
  --save_reference \
  -profile singularity -resume  
```

#### Run using prebuilt genome index:
```bash
nextflow run nf-core/scrnaseq -r 4.0.0 \
  --input samplesheet.csv \
  --outdir ./output \
  --fasta /path/to/genome.fa \
  --gtf /path/to/annotations.gtf \
  --simpleaf_index /path/to/prebuilt/index/ \
  --aligner simpleaf \
  --protocol 10XV3 \
  -profile singularity -resume
```

#### Run using prebuilt 10x reference genome index:
```bash
nextflow run nf-core/scrnaseq -r 4.0.0 \
  --input samplesheet.csv \
  --outdir ./output \
  --fasta /path/to/genome.fa \
  --gtf /path/to/annotations.gtf \
  --cellranger_index /path/to/prebuilt/index/ \
  --multiqc_title scrnaseq_gex_testrun \
  --aligner cellranger \
  --protocol auto \
  -profile singularity -resume
```

## Reference Genome Information

To save space it is recommended reference genomes be indexed ONCE and then all future runs should point to the pre-built index.

### Generate new genome index:
If your reference index has not been generated yet, make sure to use the `--save_reference` option so the index is saved with the output. Example provided above. Once generated, move the index with appropriate versioning information to the BISR reference genome library directory for future use:
```
/lustre/home/mccbnfolab/ref_genomes/nextflow/
```

### Point Nextflow to existing indexes:
If your reference index has already been compiled, then use the appropriate options to direct Nextflow to these pre-generated index files in addition to the GTF and Fasta files.

### Available Pre-built References:
- 10x Genomics Cell Ranger Human and Mouse prebuilt indices: `/vcu_gpfs2/home/mccbnfolab/src/cellranger-6.0.1/refdata/`

### Common Parameters for Single-Cell Analysis:
- **--aligner**: Choose from 'simpleaf' (default), 'star', or 'kallisto'
- **--protocol**: Specify chemistry ('10XV1', '10XV2', '10XV3', '10XV4', or 'auto')
- **--expected_cells**: Number in samplesheet per sample
- **--skip_emptydrops**: Skip empty droplet detection if needed
- **--save_reference**: Save generated indices for future use

### Important Notes:
- **Please make sure to set reference paths to your specific organism**
- Make sure your FastQ files follow the standard 10X naming convention
- Verify that expected cell counts are reasonable for your experiment
- Check that the protocol matches your 10X chemistry version
- Ensure sufficient disk space for intermediate files in the work directory

### FAQ and Troubleshooting
- What do I do if my job is prematurely terminated?
	- nextflow `-resume` argument that will direct nextflow to use cached processes and skip to process tasks that have not been completed successfully.
	- We recommend submitting your jobs on the server through a bash slurm job script and using `#SBATCH --output` and `#SBATCH --error`. This will allow you store logs that contain command line outputs and errors generated by nextflow.
	- Nextflow generates its own logs everytime you execute the pipeline. A new log file is created for the run each time it is started ore resumed. By default, log files are named `.nextflow.log`, `.nextflow1.log` and so on.