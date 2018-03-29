**VCF managing**

Print the chr order:

`grep -v "#" in.vcf | cut -f 1 | uniq | tr "\n" " "`

Sort by chr number:

`cat in.vcf | awk '$1 ~ /^#/ {print $0;next} {print $0 | "LC_ALL=C sort -k1,1 -k2,2n"}' > out.sorted.vcf`

** Managing BED files **

Cut by first column, sort and show unique:

`cut -f 1 Twist_Target_hg19.bed | sort | uniq -c`

** Print jobs **

`sacct -u <user_name> --format "JobID,JobName%50,State,Start" -S YYYY-MM-DD-HH:MM:SS`

** Extract a list with positions from vcf (indels) **

cat indels.vcf | vcf-annotate --fill-type | awk '{if($8 ~ /snp/)print $1"\t"$2"\t"$2; else if($8 ~ /del/)print $1"\t"$2"\t"$2; else if($8 ~ /ins/)print $1"\t"$2"\t"$2+(length($5))}' > indels_list.txt