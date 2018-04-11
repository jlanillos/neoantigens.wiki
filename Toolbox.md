# Toolbox

This entry page contains the tools necessary to run the workflow and others.

Note: create a Conda environment with the Python version of your choice (in case any tool needs a specific version, it will be specified). 

Example (chosen environment name: neoantigen_py36, python version: 3.6:


`conda create -n neoantigen_py36 python=3.6`

_Activate the environment every time you install a new tool and run analysis_


`source activate neoantigen_py36`


## Tools with Conda Installation*
* _Only two variant callers do not offer Conda installation_

### Utilities

_Note: add an explanation why each of these tools will be used. Add links to more info_

**Snakemake**

**seqtk**

**bcftools**

**samtools**

**RSeQC*
[http://rseqc.sourceforge.net/](http://rseqc.sourceforge.net/)

### Alignment and RNAseq data handling

**Hisat2**

**StringTie**

**Kallisto**

**Cufflinks**

**BWA**

**GATK**


### Variant calling

_During this project, the idea is to use several variant callers and merge/find a consensus for the somatic non-synonymous mutations found that will be annotated._

**Strelka**

**Vardict**

**Mutect2** (it is part of GATK)

### Variant Annotation

**Variant Effect Predictor**

Sequence Ontology

Main usage:

`VEP=/../tools/pvacseq/ensembl-vep/vep`
`PLUGGING_DIR=/../tools/pvacseq/VEP_plugins/`
`INPUT=input.vcf`
`OUTPUT=vep_input.vcf`
`REF=~/.vep/homo_sapiens/91_GRCh37/Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz`

`perl $VEP --input_file $INPUT --format vcf --output_file $OUTPUT --vcf --symbol --terms SO --plugin **Downstream** --plugin **Wildtype** --dir_plugins $PLUGGING_DIR --offline --fork 4 --fasta $REF --grch37 --variant_class`

## MUTATIONAL SIGNATURES 

**MutationalPatterns**

[https://github.com/UMCUGenetics/MutationalPatterns](https://github.com/UMCUGenetics/MutationalPatterns)

**SuperFreq**

[https://github.com/ChristofferFlensburg/superFreq](https://github.com/ChristofferFlensburg/superFreq)

**DeconstructSign**

[https://github.com/raerose01/deconstructSigs](https://github.com/raerose01/deconstructSigs)