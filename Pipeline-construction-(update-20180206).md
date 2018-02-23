## DATA PREPROCESSING (DNAseq)

Input: indexed genome reference, fastq input files (paired-end)

Output: recalibrated BAM files and metrics report 

Tools: TrimGalore and CutAdapt (Trimming), FastQC+MultiQC (Data QC), BWAmem (alignment), Picard Tools(MarkDuplicates, Sort), GATK Indel Realignment and Base Recalibration, Picard Tools and Sambamba (metrics calculation: alignment, coverage)

## DATA PREPROCESSING (RNAseq)

STAR Aligner + GATK Best Practices for RNAseq

## VARIANT CALLING AND ANNOTATION

Input: recalibrated BAM files

List of Tools (calling): VarDict, Mutect2 (GATK), VarScan2, Strelka
List of annotators: VariantAnottator and Oncotator (Variant Annotation)
Output: VCF files with the annotated variants

## NEOANTIGEN PREDICTION

### 1) Accurate genome-level predictor of neoantigens: Neopepsee

Input: RNAseq data (fastq), 

https://sourceforge.net/p/neopepsee/wiki/Home/[https://sourceforge.net/p/neopepsee/wiki/Home/]

### 2) pVAC-Seq
https://github.com/griffithlab/pVAC-Seq[https://github.com/griffithlab/pVAC-Seq]


http://pvactools.readthedocs.io/en/latest/install.html[http://pvactools.readthedocs.io/en/latest/install.html]

Install IEDB:

http://www.iedb.org/[http://www.iedb.org/]

### 3) Neoantigen fitness model


## PRIORITIZATION

## VISUALIZATION