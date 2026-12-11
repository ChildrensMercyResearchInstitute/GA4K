# Genomic Answers for Kids

The Children’s Mercy Research Institute is undertaking a research initiative to build a first-of-its-kind pediatric data repository to facilitate the search for answers and novel treatments for pediatric genetic conditions. Our goal is to collect genomic data and health information for 30,000 children and their families over the next seven years, creating a database of nearly 100,000 genomes. For more details, please visit:

  https://www.childrensmercy.org/childrens-mercy-research-institute/studies-and-trials/genomic-answers-for-kids/

# Data Releases

## Release 1 (R1; 2022)

This release contains high-quality long read sequencing data accompanying the analysis of first 1000+ probands and their familes (XXX et al; doi: YYY). The following describes the content of each subdirectory:
 - pacbio_snv_vcf/ : High-quality PacBio small/single nucleotide variants (SNVs)
 - pacbio_sv_vcf/ : High-quality PacBio structural variants (SVs) called with PBSV
Genome Build for the vcf files: GRCh38

## Release 2 (R2; 2026)

We generated SV allele-frequency (AF) tables from 1,935 unrelated GA4K/CGGL probands sequenced with HiFi-GS (inclusion >10x, mean coverage 33x) and called against GRCh38 with Sawfish. Probands encompassed five inferred genetic ancestry cohorts. SV calls were benchmarked against gnomAD-SV v4.1, showing most SVs—most notably insertions—are not present in short-read population reference datasets. When additionally benchmarked against the long-read reference HPRC-R2, matching was greatly improved—particularly for insertions. Two complementary catalogues are provided: a non-merged breakpoint-exact table (2,413,063 records; 94.2% rare (AF<0.01); median 185 bp) that avoids implementing any merging protocols, as well as a merged table using SVX (548,249 records; median 182 bp) that unifies potentially shared variants obscured by breakpoint imprecision. AF was calculated with respect to diploid status (AN=2) across the full cohort and in ancestry-specific subcohorts. Records across both catalogues are annotated with protein-coding genes and features (GENCODE v45; Intron, UTR, Exon, CDS) and repeat region intersection (RepeatMasker class).
Associated Publication:

Directory:
- R2_Nonmerged_Sawfish_SV_Calls/
- R2_Merged_SVX_Sawfish_SV_Calls/
- R2_Related_Summary_Figures/

Genome Build for the tsv files: GRCh38
