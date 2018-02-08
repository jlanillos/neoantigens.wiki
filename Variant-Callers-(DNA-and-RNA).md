During this project, the idea is to use several variant callers and merge/find a consensus for the somatic non-synonymous mutations found that will be annotated. Below, a brief description of the variant callers planned to be implemented:

**MUTECT2**[software info](https://software.broadinstitute.org/gatk/documentation/tooldocs/3.8-0/org_broadinstitute_gatk_tools_walkers_cancer_m2_MuTect2.php)


Somatic SNP and indel caller that combines the DREAM challenge-winning somatic genotyping engine of the original MuTect (Cibulskis et al., 2013) with the assembly-based machinery of HaplotypeCaller.

MuTect2 also differs from the HaplotypeCaller in that it does apply some hard filters to variants before producing output. 

_Caveats_
As noted in several places in the documentation, MuTect2 is currently released under BETA status; it is NOT recommended for production work and is NOT available for commercial/for-profit licensing.
MuTect2 currently only supports the calling of a single tumor-normal pair at a time.
Tumor-only variant calling is possible but it is NOT supported and we will not answer any questions about it until it becomes a supported feature.
Some of the arguments listed below are not functional; they are exclusive to HaplotypeCaller and are listed here due to technical entanglements in the code. This will be resolved in the upcoming GATK 4 release.


**VarDict**

**VarScan2**