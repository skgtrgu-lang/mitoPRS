# OXPHOS-PRS in Exenatide-PD3: construction

Oxidative phosphorylation (OXPHOS) PD polygenic score, built with PRSice-2
(PRSet) from the Arena et al. 2024 gene list and applied to whole-genome
sequencing from the Exenatide-PD3 trial.

## Gene set

124 genes from Arena et al. 2024 (Ann Neurol), Table S1 (patent LU502780,
Table 9). Symbols checked against GENCODE v44 (one update: TAZ to TAFAZZIN).
X-linked genes contribute no SNPs because the base GWAS is autosomal.

## Data

| Input | Description |
|---|---|
| Base | Nalls et al. 2019 PD GWAS, GWAS Catalog GCST009325 (harmonised, GRCh38). Harmonisation codes 10-13; non-palindromic biallelic SNPs; IDs CHR:BP; duplicated IDs removed (40) |
| Target | Exenatide-PD3 WGS (GP2 DRAGEN joint call, GRCh38), 171 individuals. Variants passing GP2 quality control (DRAGEN machine-learning variant filter, FILTER = PASS), biallelic SNVs, MAF >= 1% and variant missingness <= 5% in this cohort, duplicated CHR:BP IDs removed |
| LD reference | 1000 Genomes phase 3 (30x, GRCh38), 525 unrelated EUR founders, autosomal biallelic SNPs, MAF > 1% |
| Annotation | GENCODE v44 GTF (features: exon, gene, protein_coding, CDS) |

## Commands

Target QC (plink2, per chromosome):

```bash
plink2 --pfile chr${c} \
  --var-filter \
  --snps-only just-acgt --max-alleles 2 \
  --maf 0.01 --geno 0.05 \
  --set-all-var-ids '@:#' --output-chr 26 \
  --rm-dup exclude-all \
  --make-bed --out target_chr${c}
```

PRSet (PRSice-2 v2.3.5):

```bash
PRSice --base nalls2019_chrbp.tsv --snp SNP --chr CHR --bp BP --A1 A1 --A2 A2 \
  --stat BETA --beta --pvalue P --extract nalls2019_dedup.valid \
  --target target_chr# --ld 1000G_EUR_auto \
  --gtf gencode.v44.annotation.gtf.gz --msigdb mito_sets.gmt \
  --clump-kb 250 --clump-r2 0.1 --clump-p 1 \
  --bar-levels 0.019,1 --fastscore --no-full --no-regress --score avg \
  --print-snp --out pd3_mitoPRS
```

## Comparison with Arena et al. 2024

Arena column from the published methods ("PRSice2 with default settings") and
Supplementary Table 3. [confirm] marks details not stated in the paper.

| Component | Arena et al. 2024 | This build |
|---|---|---|
| Software | PRSice-2 (PRSet), R package, default settings; version [confirm] | PRSice-2 v2.3.5 (PRSet), command line |
| Base GWAS | Nalls et al. 2019; with or without 23andMe [confirm] | Nalls et al. 2019, public summary statistics (GWAS Catalog GCST009325, harmonised) |
| Genome build | [confirm] | GRCh38 |
| Base QC | [confirm] | Harmonisation codes 10-13; non-palindromic biallelic SNPs; 40 duplicated IDs removed |
| Target data | Imputed array genotypes (Luxembourg Parkinson's Study; COURAGE-PD) | WGS (GP2 DRAGEN joint call), 171 individuals |
| Imputation panel and INFO filter | [confirm] | Not applicable (WGS) |
| Target MAF filter | [confirm] | MAF >= 1% |
| Target variant QC | [confirm] | Variants passing GP2 quality control (DRAGEN machine-learning variant filter, FILTER = PASS); biallelic SNVs only; variant missingness <= 5% in this cohort |
| Ancestry of target | [confirm] | EUR for primary analysis |
| Gene list | Oxidative phosphorylation, 124 genes (Table S1) | Same 124 genes |
| Gene annotation (GTF) | [confirm] | GENCODE v44 |
| Region definition | Gene regions; flanking windows [confirm] (default: none) | Gene body only, no flanking windows |
| Feature types | Default [confirm] | Default (exon, gene, protein_coding, CDS) |
| LD reference for clumping | Target sample (default) [confirm] | 1000 Genomes EUR, 525 unrelated founders, MAF > 1% |
| Clumping | r2 < 0.1, 250 kb | r2 < 0.1, 250 kb |
| Clump P (`--clump-p`) | Default 1 [confirm] | 1 |
| MHC / sex chromosomes | [confirm] | Autosomes only (base is autosomal); MHC not excluded |
| P-value thresholds | High-resolution scan 5e-8 to 0.5; best fit to PD status within each cohort | Fixed (no fitting) |
| Fitting phenotype and covariates | PD case-control; covariates [confirm] | None (no regression) |
| Score | Average (default) [confirm] | Average |
| Missing genotypes | Mean imputation (default) [confirm] | Mean imputation (default) |
| **Luxembourg Parkinson's Study: best-fit threshold and clumped SNPs** | **P < 0.019: 173 SNPs** | **P < 0.019: 51 SNPs** |
| **COURAGE-PD: best-fit threshold and clumped SNPs** | **P < 0.07335: 618 SNPs** | **P < 0.07335: 143 SNPs** |
| Clumped SNPs at P <= 1 | Not reported | 942 |

Base variants: 14,819,254. Target variants overlapping base: 6,056,964.
