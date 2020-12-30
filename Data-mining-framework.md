## Unknown sequence mining framework

In this study, we have developed a systematic framework to identify the so-called ‘dark’ sequence matter hidden within the publicly available human metagenomic datasets. This framework automatically cleans and filters short read sequence datasets before assembling them into larger contigs for taxonomic classification and investigation. This comprehensive analyses framework can identify taxonomically unknown contigs and can be applied to any human microbiome study.

A brief overview of the analyses steps is shown in the figure here:

![Framework](https://raw.githubusercontent.com/sejmodha/Unknown-Sequences/gh-pages/images/Jan2020_rulegraph_modified_writeup_with_scriptnames.svg)

### Installation

#### Prerequisits:

You would require `miniconda` or `anaconda` installed on your machine.

1. Clone this repository on your local machine.
2. Create a new conda environment for program installation using `conda env create -f phase1.yml` - This should ensure that all programs required for the analyses are installed properly in this new environment.
3. Create a new environment for snakemake install using `conda env create -f snakemake.yml`
4. Download the following databases:
    - [BLAST `nt` databases](https://ftp.ncbi.nlm.nih.gov/blast/db/)
    - [BLAST `nr` databases in FASTA format](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/) - These FASTA sequences will need to be formatted into `diamond` compatible database 
    - `BWA` index of the human genome sequence 
5. Generate a `config` file in `JSON` format - A sample config file is available in this repository that can be modified with updated `PATH` for all variables included in the config file.
6. Select the single-end or paired-end analysis snakemake workflow to run the analysis pipeline.


