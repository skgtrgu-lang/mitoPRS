# OXPHOS-PRS in Exenatide-PD3: construction

Oxidative phosphorylation (OXPHOS) PD polygenic score, built with PRSice-2
(PRSet) from the Arena et al. 2024 gene list. SNPs are selected entirely from
external data (Nalls 2019 weights, 1000 Genomes EUR for clumping) and the fixed
SNP list is then applied to the Exenatide-PD3 trial.

## Application cohort: Exenatide-PD3

- Phase 3 RCT: exenatide 2 mg once weekly vs placebo, 96 weeks, UK multicentre;
  194 randomised (97 / 97)
- Negative trial: no difference in MDS-UPDRS III OFF at week 96 (Vijiaratnam et
  al., Lancet 2025)
- WGS (GP2) linked to clinical data in 158 participants
- OXPHOS-PRS analysis (EUR only): clinical n = 135 (placebo 63, exenatide 72);
  plasma biomarker n = 129 (placebo 59, exenatide 70)

## Gene set

124 genes from Arena et al. 2024 (Ann Neurol), Table S1 (patent LU502780,
Table 9). Symbols checked against GENCODE v44 (one update: TAZ to TAFAZZIN).
X-linked genes contribute no SNPs because the base GWAS is autosomal.

## Data

| Input | Description |
|---|---|
| Base | Nalls et al. 2019 PD GWAS, GWAS Catalog GCST009325 (harmonised, GRCh38). Harmonisation codes 10-13; non-palindromic biallelic SNPs; IDs CHR:BP; duplicated IDs removed (40) |
| Derivation panel (SNP selection and LD) | 1000 Genomes phase 3 (30x, GRCh38), 525 unrelated EUR founders, autosomal biallelic SNPs, MAF > 1% |
| Annotation | GENCODE v44 GTF (features: exon, gene, protein_coding, CDS) |
| Application cohort | Exenatide-PD3 WGS (GP2 DRAGEN joint call, GRCh38). Variants passing GP2 quality control (DRAGEN machine-learning variant filter, FILTER = PASS), biallelic SNVs, MAF >= 1% and variant missingness <= 5% in this cohort, duplicated CHR:BP IDs removed |

## Commands

SNP selection (PRSet, PRSice-2 v2.3.5), with 1000G EUR as both the candidate
SNP pool and the LD source. No trial data are used.

```bash
PRSice --base nalls2019_chrbp.tsv --snp SNP --chr CHR --bp BP --A1 A1 --A2 A2 \
  --stat BETA --beta --pvalue P --extract nalls2019_dedup.valid \
  --target 1000G_EUR_auto \
  --gtf gencode.v44.annotation.gtf.gz --msigdb mito_sets.gmt \
  --clump-kb 250 --clump-r2 0.1 --clump-p 1 \
  --bar-levels 0.019,0.07335,1 --fastscore --no-full --no-regress --score avg \
  --print-snp --out oxphos_1000G
```

The clumped SNPs, effect alleles and Nalls betas at each threshold are then
applied to Exenatide-PD3 with plink2 (`--score`).

Exenatide-PD3 genotype QC (plink2, per chromosome):

```bash
plink2 --pfile chr${c} \
  --var-filter \
  --snps-only just-acgt --max-alleles 2 \
  --maf 0.01 --geno 0.05 \
  --set-all-var-ids '@:#' --output-chr 26 \
  --rm-dup exclude-all \
  --make-bed --out target_chr${c}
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
| Derivation data (C+T) | Imputed array genotypes (Luxembourg Parkinson's Study; COURAGE-PD) | 1000 Genomes EUR (525), sequencing |
| Imputation panel and INFO filter | [confirm] | Not applicable |
| Derivation MAF filter | [confirm] | MAF > 1% |
| Gene list | Oxidative phosphorylation, 124 genes (Table S1) | Same 124 genes |
| Gene annotation (GTF) | [confirm] | GENCODE v44 |
| Region definition | Gene regions; flanking windows [confirm] (default: none) | Gene body only, no flanking windows |
| Feature types | Default [confirm] | Default (exon, gene, protein_coding, CDS) |
| LD source for clumping | Derivation cohort (default) [confirm] | 1000 Genomes EUR |
| Clumping | r2 < 0.1, 250 kb | r2 < 0.1, 250 kb |
| Clump P (`--clump-p`) | Default 1 [confirm] | 1 |
| MHC / sex chromosomes | [confirm] | Autosomes only (base is autosomal); MHC not excluded |
| P-value thresholds | High-resolution scan 5e-8 to 0.5; best fit to PD status within each cohort | Fixed a priori: 0.019 and 0.07335 (Arena best-fit values), and 1 |
| Fitting phenotype and covariates | PD case-control; covariates [confirm] | None (no regression) |
| Score | Average (default) [confirm] | Average |
| **Luxembourg Parkinson's Study: best-fit threshold and clumped SNPs** | **P < 0.019: 173 SNPs** | **P < 0.019: 57 SNPs** |
| **COURAGE-PD: best-fit threshold and clumped SNPs** | **P < 0.07335: 618 SNPs** | **P < 0.07335: 159 SNPs** |
| Clumped SNPs at P <= 1 | Not reported | 1,116 |

Base variants: 14,819,254. Base variants present in the 1000G EUR panel:
6,528,549.

C+T is a pair: thresholds are optimised for the clumped list from the same
derivation data. Because this build was derived in different data, applying
Arena's best-fit thresholds selects a different SNP set; the gap in SNP counts
reflects differences in derivation data and variant QC, not the thresholds.
