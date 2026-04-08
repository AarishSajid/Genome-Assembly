# Vertebrate Genome Assembly Pipeline
### Using HiFi, Bionano, and Hi-C Data

> Galaxy Training Network | VGP Pipeline — April 2026

This repository follows the [Vertebrate Genomes Project (VGP)](https://vertebrategenomesproject.org/) assembly pipeline to produce a chromosome-level, haplotype-phased genome assembly. The model organism is *Saccharomyces cerevisiae* S288C, assembled from synthetic reads.

---

## Data Types

Three data types are used in combination:

- **PacBio HiFi reads** (10–25 kbp, >Q20 accuracy) — contig assembly
- **Bionano optical maps** — scaffolding and contiguity
- **Illumina Hi-C reads** — chromosome-level scaffolding and phasing

---

## Objectives

- Perform de novo genome assembly using the VGP pipeline in Galaxy
- Evaluate assembly quality using reference-free metrics (Merqury, BUSCO)
- Generate chromosome-level scaffolds from contigs using Bionano and Hi-C data

---

## Data Sources

| Data Type | Source | Zenodo URL |
|---|---|---|
| HiFi reads (FASTA, 3 files) | Synthetic S288C 50× | [zenodo.org/record/6098306](https://zenodo.org/record/6098306) |
| Hi-C reads (FASTQ, paired) | SRR7126301 | [zenodo.org/record/5550653](https://zenodo.org/record/5550653) |
| Bionano optical maps | Provided in workflow | [zenodo.org/record/5887339](https://zenodo.org/record/5887339) |

> **Minimum recommended coverage:** 30× HiFi and 60× Hi-C for diploid genomes.

---

## Methods

### 4.1 HiFi Preprocessing (Cutadapt)

Entire reads containing PacBio adapter sequences are discarded (not trimmed) due to the non-positional nature of adapters in SMRT reads.

| Parameter | Value |
|---|---|
| Mode | Single-end |
| Adapter 1 | `ATCTCTCTCAACAACAACAACGGAGGAGGAGGAAAAGAGAGAGAT` |
| Adapter 2 | `ATCTCTCTCTTTTCCTCCTCCTCCGTTGTTGTTGTTGAGAGAGAT` |
| Max error rate | 0.1 |
| Min overlap | 35 bp |
| Action on match | Discard entire read |

### 4.2 Genome Profiling (Meryl + GenomeScope2)

K-mer counts are generated from trimmed HiFi reads using Meryl, then passed to GenomeScope2 to estimate genome size, heterozygosity, ploidy, and sequencing error rate prior to assembly.

### 4.3 Contig Assembly (hifiasm)

hifiasm is run in two modes:

- **HiC-phased mode:** HiFi + Hi-C → produces `hap1` and `hap2` phased contigs
- **Pseudohaplotype mode:** HiFi only → primary + alternate contigs (requires purging)

### 4.4 Purging (purge_dups)

Applied to pseudohaplotype assemblies only. Removes haplotypic duplications and unresolved contig overlaps. Not required for trio or HiC-phased assemblies.

### 4.5 Scaffolding

Two scaffolding rounds are performed sequentially:

1. **Bionano Solve (WF7):** Integrates optical maps to produce sized-gap scaffolds
2. **YaHS (WF8):** Uses aligned Hi-C read pairs to produce chromosome-level scaffolds

---

## Pipeline Summary

| Step | Tool | Input → Output |
|---|---|---|
| 1 | Cutadapt | Raw HiFi FASTA → Adapter-filtered reads |
| 2 | Meryl | Filtered HiFi → K-mer database |
| 3 | GenomeScope2 | K-mer database → Genome profile |
| 4 | hifiasm | HiFi (+ Hi-C) → Contigs (GFA) |
| 5 | purge_dups | Primary contigs → Purged contigs |
| 6 | Bionano Solve | Contigs + optical maps → Scaffolds |
| 7 | YaHS | Scaffolds + Hi-C alignments → Chr-level scaffolds |
| 8 | Pretext | Hi-C + scaffolds → Contact map |
| 9 | Merqury / BUSCO | Final assembly → QC metrics |

---

## Quality Control Checkpoints

| Stage | Tool / Output | What to Record |
|---|---|---|
| Genome profiling | GenomeScope2 plot | Genome size, heterozygosity, ploidy |
| Post-assembly | Merqury QV + completeness | Assembly accuracy (QV score) |
| Post-assembly | BUSCO bar chart | Gene space completeness (C/S/D/F/M) |
| Post-assembly | assembly-stats table | N50, total length, contig count |
| Post-purging | purge_dups histogram | Coverage cutoffs for duplication removal |
| Post-Bionano | Scaffold summary report | N50 and scaffold count improvement |
| Pre-YaHS | Pretext contact map | Baseline Hi-C signal |
| Final | Pretext contact map | Chromosome-level scaffold structure |

---

## Results

### 1. GenomeScope2 — Genome Profile
> Run after Meryl k-mer counting. Shows estimated genome size, heterozygosity, and ploidy.
<img width="2000" height="2000" alt="Galaxy22- GenomeScope on dataset 19 Transformed linear plot" src="https://github.com/user-attachments/assets/8c6c3cc0-c583-43c4-81de-6d4b030331a0" />
---

### 2. Merqury — QV Score & Completeness
> Run on the hifiasm output. Reports k-mer based quality value and assembly completeness.

<img width="1800" height="1500" alt="Galaxy62- output_merqury assembly_01 spectra-cn fl" src="https://github.com/user-attachments/assets/e158cbb5-0d4a-4e44-9778-a55a12519912" />

<img width="1800" height="1500" alt="Galaxy65- output_merqury assembly_02 spectra-cn fl" src="https://github.com/user-attachments/assets/a7ad58dc-e72c-42f2-aa38-50584d935aab" />

<img width="1800" height="1500" alt="Galaxy71- output_merqury spectra-cn fl" src="https://github.com/user-attachments/assets/246bfe3f-bd0d-468a-b01b-8a821c67544b" />

---

### 4. BUSCO — Gene Space Completeness
> Bar chart showing Complete (Single/Duplicated), Fragmented, and Missing gene percentages.

<img width="2362" height="1771" alt="Galaxy52- Busco on dataset 44_ Summary image - Specific lineage" src="https://github.com/user-attachments/assets/13200636-1d0e-4670-bc32-cd82ff75f7c6" />

<img width="2362" height="1771" alt="Galaxy55- Busco on dataset 45_ Summary image - Specific lineage" src="https://github.com/user-attachments/assets/3573b406-137a-463e-a1f4-be3b6ef79141" />

---

### 6. Bionano Scaffold Summary
> Captured after Workflow 7 (Bionano Solve). Shows N50 and scaffold count improvement over contigs.

<img width="1699" height="292" alt="image" src="https://github.com/user-attachments/assets/9add6c58-0a8a-44c3-a411-60fe4c619582" />

---

### 7. Pretext Hi-C Contact Map — Pre-YaHS (Baseline)
> Generated before YaHS scaffolding. Shows the raw Hi-C signal before chromosome-level ordering.

<img width="1000" height="1000" alt="Galaxy88- pretext_snapshotFullMap" src="https://github.com/user-attachments/assets/b32bca01-e085-479d-81f9-c17760707b46" />

---

### 8. Pretext Hi-C Contact Map — Final ⭐

<img width="1000" height="1000" alt="Galaxy123- pretext_snapshotFullMap" src="https://github.com/user-attachments/assets/ade46b23-50bb-414c-b161-9df7fce09de8" />



---

## Conclusion

The VGP pipeline produces a chromosome-level, haplotype-phased genome assembly through iterative integration of HiFi contigs, Bionano optical scaffolding, and Hi-C chromatin conformation data. Assembly quality is evaluated at each stage using k-mer completeness (Merqury), gene-space completeness (BUSCO), and visual inspection of Hi-C contact maps (Pretext).
