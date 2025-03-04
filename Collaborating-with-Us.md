# Collaborating with Us

## Our Expectations
All projects are built differently therefore we expect clear project descriptions and communication from our collaborators. Processing of your data through our highly automated pipeline can ensure a speedy turnover but not speedy results. What do I mean by this? One important goal of our core is evaluate the quality of your data. If there are quality issues or issues requiring troubleshooting we ask that you please give us time and patience to resolve these issues when they come up. Here at the Bioinformatics Shared Resource we want to see you and your lab succeed, with reliable and reproducible science. Given the nature of this work, we ask you to please submit your tickets many weeks before your expected deadlines.

## Understanding the BISR Workflow
In order to analyze your data we follow the following workflow:
1) Ticket or verbal request is made to our core
2) Samplesheets are requested for your data
3) Pipelines are ran and our "First Pass Deliverables" are generated (turnaround time are fast)
4) We setup a meeting to discuss these first set of results
5) Afterwards begins any "Post Hoc Analyses" (turnaround times vary, depending on the complexity)

## Pipelines
Currently we utilize standardized pipelines for [RNA-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/RNA%E2%80%90seq-Overview) that come from the [nf-core](https://nf-co.re/) team. By using these pipelines we hope to contribute to the reproducibility of your analyses (and your studies). If you find a pipeline of interest within the nf-core website (or some other location) we would be happy to have a consultation where we can discuss the feasibility of running this pipeline for your datasets.
<!-- 
[ChIP-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/Peak-Calling-Overview),
[ATAC-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/Peak-Calling-Overview),
and [scRNA-seq](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/scRNA%E2%80%90seq-Overview)
We also have custom pipelines for WGS that are documented here
-->

## Providing Samplesheets
Data organization is essential for data analysis and we ask you to provide a sample sheet with the name of your samples plus any clinical/metadata. We know that data can change/be added over time but this data needs to be correctly linked or else this will delay our analyses. Please visit the [Preparing a Samplesheet](https://github.com/VCU-Bioinformatics-Core/bioinformatics-epicenter-pipelines/wiki/Samplesheet) section in order to understand our requirements.

## Frequently Asked Questions
* _Are you the same Bioinformatics core as found on the Massey website?_ Yes, for convenience the link is here: [Massey Website: About the Bioinformatics Shared Resource](https://www.masseycancercenter.org/research/shared-resource-cores/bioinformatics/)
* _What can slow down my analyses?_ No samplesheet, insufficient background communication, etc
* _What about projects that might require a custom pipeline?_ If your data type does not have a pipeline then creating one can be a months long process, plan accordingly. 
* _Can you run a `nf-core` pipeline you currently do not support?_ The `nf-core` team has set up a powerful system to utilize their pipelines out of the box. There is still some legwork we have to do but we would be happy to discuss the feasibility of introducing a new `nf-core` pipeline.