Biol 343 Final project
Zebrafish Cortisol Development
Ben Engel

## Project overview 
    This repository contains the RNA-seq differential gene expression analysis (DEG) of 1 day post fertilization zebrafish larvae. There are 23 samples and 36,684 genes listed in total. The study investigates global transcriptomic alterations in response to cortisol treatment (V) and DMSO control (C). This spans across two strains denoted AB and fmr1, wild type and fmr1 knockout respectively.
## Repository structure
    - 192_Raw_Fastq: These are the raw files copied over 
    - 192_TrimmedFiles: This directory contains the fastq files after trimming 
    - Alignment: this directory contains a QC summary, as well as the output data from STAR
    - Counting: Consists of marked duplicate reads and another aggregated QC report with the marked duplicates included in the QC
    - Pre-trimmed_QC_and_analysis: This consists of the raw fastqc files, and a QC report on those raw reads 
    - Trimmed_QC_analysis: contains the fastqc files post trimming and a QC report post trimming
    - zebrafish_genome: This holds the generated genome directory used for alignments 
    - .gitignore: A list of larger files that did not need to be included in syncs 
    - env.yaml: The authors environment file containing the channels and dependencies of the repository
    - fastq.ipynb: This is the notebook in which the entire analysis took place (containing all steps and generated plots) 
    - manifest.tsv: the manifest that was not used for alignment, this one contains every single sample from 1dpf-5dpf
    - manifest2.tsv: This manifest was used for alignments and only contains the 1dpf sampples 
    - README.md: This file contains instructions and a rubric for the final project 
    - star_counts.tsv: A gene read count matrix generated from the star aligned reads, this was used as input for DEG analysis
    - star_counts.tsv.summary: A summary log accompanying the star_counts.tsv, this file reports reads thart were assigned vs. unassigned and reports on other features