
# EPP622 Test 3: Genome Assembly and Annotation of *Liriomyza sativae*

**Student:** Jigyasa Somani  
**Course:** EPP622 – Bioinformatics Applications  
**Institution:** University of Tennessee, Knoxville  
**Computing platform:** ISAAC High-Performance Computing Cluster

---

## 1. Introduction

For Test 3, I selected *Liriomyza sativae* (vegetable leafminer), a dipteran insect species, to perform de novo genome assembly and structural gene annotation using publicly available PacBio HiFi sequencing data.

The objectives of this project were to:

1. Download publicly available PacBio HiFi sequencing reads.
2. Preprocess the sequencing reads using fastplong.
3. Assemble the genome using Hifiasm.
4. Evaluate genome assembly contiguity using BBMap.
5. Assess nucleotide assembly completeness using Compleasm.
6. Predict protein-coding genes using Helixer.
7. Extract predicted protein sequences using GFFREAD.
8. Evaluate predicted protein completeness using Compleasm.
9. Generate gene annotation statistics using AGAT.
10. Compare the results with the published reference genome.

## 2. Sequencing Dataset

| Parameter | Information |
|---|---|
| Organism | *Liriomyza sativae* |
| Common name | Vegetable leafminer |
| Taxonomic order | Diptera |
| Sequencing technology | PacBio HiFi |
| Sequencing instrument | PacBio Revio |
| SRA run accession | SRR32581918 |
| BioProject | PRJNA1232231 |
| Total reads | 1,048,649 |
| Total bases | 20,808,799,464 |
| Assembly software | Hifiasm |

**SRA dataset:**  
https://www.ncbi.nlm.nih.gov/sra/SRR32581918

**BioProject:**  
https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1232231

PacBio HiFi reads were selected because their long read lengths and high sequencing accuracy make them suitable for de novo genome assembly.

## 3. Bioinformatics Workflow

The overall workflow was:

```text
PacBio HiFi sequencing reads
          |
          v
Download from ENA
          |
          v
fastplong preprocessing
          |
          v
Hifiasm genome assembly
          |
          +-----------------------+
          |                       |
          v                       v
BBMap assembly statistics    Compleasm nucleotide
          |                       |
          +-----------+-----------+
                      |
                      v
             Helixer gene prediction
                      |
                      v
             GFFREAD protein extraction
                      |
             +--------+--------+
             |                 |
             v                 v
     Compleasm protein     AGAT statistics
             |                 |
             +--------+--------+
                      |
                      v
              Results comparison
```

The analyses were organized into separate directories for raw sequencing data, genome assembly, annotation, reference information, scripts, and SLURM logs.

The main working directory was:

```bash
/lustre/isaac24/proj/UTK0505/jsomani/test3
```

