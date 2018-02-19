**VCF managing**

Print the chr order:

`grep -v "#" in.vcf | cut -f 1 | uniq | tr "\n" " "`

Sort by chr number:

`cat in.vcf | awk '$1 ~ /^#/ {print $0;next} {print $0 | "LC_ALL=C sort -k1,1 -k2,2n"}' > out.sorted.vcf`