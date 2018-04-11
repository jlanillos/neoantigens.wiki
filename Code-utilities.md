**VCF managing**

* Filtering PASS filters variants:

`vcftools --vcf input.vcf --remove-filtered-all --recode --recode-INFO-all --out PASS_input.vcf`

* Filtering to get "Somatic Variants":

`grep -E "(^#|\STATUS=StrongSomatic)" input.vcf > output.vcf`

* Print the chr order:

`grep -v "#" in.vcf | cut -f 1 | uniq | tr "\n" " "`

* Sort by chr number:

`cat in.vcf | awk '$1 ~ /^#/ {print $0;next} {print $0 | "LC_ALL=C sort -k1,1 -k2,2n"}' > out.sorted.vcf`

* Remove samples from VCF:

`vcftools --vcf input.vcf --remove list_to_remove.txt --recode --recode-INFO-all --out <output_name>`

**Managing BED files**

* Cut by first column, sort and show unique:

`cut -f 1 Twist_Target_hg19.bed | sort | uniq -c`

**Print jobs**

`sacct -u <user_name> --format "JobID,JobName%50,State,Start" -S YYYY-MM-DD-HH:MM:SS`

**Rename files**

If you get a file like "whatever.recode.vcf" and want to remove "remove.vcf", do:

`for fname in *.recode.vcf ; do mv "$fname" "$(echo "$fname" | sed -r 's/.recode.vcf//')" ; done`

# Prepare "file list" for bam_readcount

_Use the VCF file from the tumor/normal DNA variant calling analysis_

## snvs:
1. Extract substitutions only

`vcftools --vcf input.vcf --remove-indels --recode --recode-INFO-all --out SNPs_only.vcf`

2. Prepare the vcf input for bcftools

`bgzip SNPs_only.vcf.recode.vcf`
`tabix SNPs_only.vcf.recode.vcf.gz`

3. Convert vcf into bcf using bcftools

`bcftools view -O u -o SNPs_only.vcf.recode.bcf SNPs_only.vcf.recode.vcf.gz`

4. Extract the list of SNPs

`bcftools query -f '%CHROM\t%POS\t%POS\n' input.bcf > snvs_file_list.txt`

## Indels

1. Extract a list with positions from vcf (indels)**

`vcftools --vcf input.vcf --keep-only-indels --recode --recode-INFO-all --out indels_only.vcf`


`cat indels_only.vcf | vcf-annotate --fill-type | awk '{if($8 ~ /snp/)print $1"\t"$2"\t"$2; else if($8 ~ /del/)print $1"\t"$2"\t"$2; else if($8 ~ /ins/)print $1"\t"$2"\t"$2+(length($5))}' > indels_file_list.txt`


_snvs_file_list.txt and indels_file_list.txt will be ready to be used as input lists for bam-readcount_


`bam-readcount -f <ref.fa> -l <snvs/indels_file_list.txt> -w 1 -i (only for indels) <input DNA or RNA.bam> > <bam-readcount.out.txt`
