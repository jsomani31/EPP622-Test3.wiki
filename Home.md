Welcome to the EPP622-Test3 wiki!

# EPP622 Test 3: Genome Annotation of Liriomyza sativae

**Student:** Jigyasa Somani  
**Course:** EPP622 – Bioinformatics Applications  
**Institution:** University of Tennessee, Knoxville  
**Assignment:** Test 3 – Choose Your Own Adventure  
**Selected Track:** Genome Annotation  
**Organism:** *Liriomyza sativae* (vegetable leafminer)

---

## 1. Introduction

Genome assembly and annotation are important steps in understanding the genomic organization, gene content, and functional potential of an organism. Advances in long-read sequencing technologies, particularly PacBio HiFi sequencing, have improved the accuracy and continuity of genome assemblies.

For this assignment, I selected *Liriomyza sativae*, commonly known as the vegetable leafminer, an agriculturally important insect pest belonging to the order Diptera and family Agromyzidae.

The larvae feed within plant leaves, creating characteristic mines that reduce photosynthetic area and can damage economically important crops.

A genome assembly of *L. sativae* provides an opportunity to investigate the genomic characteristics of an important agricultural pest while gaining practical experience with genome assembly, quality assessment, and structural annotation.

This project follows the genome annotation workflow described in the EPP622 course wiki.

## 2. Project Objectives

The objectives of this project are:

1. Obtain publicly available PacBio HiFi sequencing reads for *Liriomyza sativae*.
2. Perform de novo genome assembly using Hifiasm.
3. Evaluate genome assembly statistics using BBMap.
4. Assess genome assembly completeness using Compleasm.
5. Perform structural gene prediction using Helixer.
6. Extract predicted protein sequences using GFFRead.
7. Assess predicted protein completeness using Compleasm.
8. Summarize genome annotation statistics using AGAT.
9. Compare the resulting assembly and annotation with the published reference genome.

## 3. Dataset Selection and Preparation

### 3.1 Selection of the Organism

The selected organism was *Liriomyza sativae*, an economically important leaf-mining insect pest.

The species was selected because:

- It is relevant to agricultural entomology and pest management.
- Publicly available PacBio HiFi sequencing data are available.
- A published genome assembly provides a reference for comparison.
- The genome is relatively compact, making it suitable for a course-based bioinformatics project.

The published genome assembly is approximately 110.98 Mb.

**Dataset information:**

| Parameter | Information |
|-----------|-------------|
| Organism | *Liriomyza sativae* |
| Common name | Vegetable leafminer |
| Order | Diptera |
| Family | Agromyzidae |
| Sequencing technology | PacBio HiFi |
| Sequencing instrument | PacBio Revio |
| BioProject | PRJNA1232231 |
| HiFi sequencing accession | SRR32581918 |
| Hi-C sequencing accession | SRR32581917 |
| Published assembly accession | GCA_051363215.1 |
| Approximate genome size | 110.98 Mb |

The PacBio HiFi sequencing dataset was selected for de novo genome assembly.

### 3.2 Setting Up the Project Directory on ISAAC

The analysis was performed using the University of Tennessee's ISAAC high-performance computing cluster.

The project working directory was:

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3
```

The project was organized into separate directories for raw sequencing data, genome assembly, annotation, quality assessment, scripts, and logs.

```text
test3/
├── raw_data/
├── assembly/
├── annotation/
├── compleasm/
├── stats/
├── scripts/
├── logs/
└── reference/
```

The directory structure was designed to keep the different stages of the genome annotation workflow organized and reproducible.

Dataset metadata were recorded in:

```text
reference/hifi_metadata.tsv
```

### 3.3 Downloading the PacBio HiFi FASTQ File

I used `curl` to retrieve the compressed PacBio HiFi FASTQ file directly from the European Nucleotide Archive (ENA).

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/test3/raw_data
```

```bash
curl -fL --retry 5 --retry-delay 10 -C - "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR325/018/SRR32581918/SRR32581918.fastq.gz" -o SRR32581918.fastq.gz
```

The options used in the command were:

- `-f`: Reports HTTP transfer errors.
- `-L`: Follows URL redirects.
- `--retry 5`: Retries the transfer up to five times following temporary failures.
- `--retry-delay 10`: Waits ten seconds between retries.
- `-C -`: Allows resuming an interrupted download.
- `-o`: Specifies the output filename.

The downloaded dataset was stored as:

```text
raw_data/SRR32581918.fastq.gz
```

The download completed successfully.

### 3.4 Verification of Downloaded PacBio HiFi Reads

After downloading the PacBio HiFi sequencing dataset, I verified the file size to confirm that the download was complete.

The following command was used:

```bash
stat -c '%n %s bytes' SRR32581918.fastq.gz
```

**Output:**

```text
SRR32581918.fastq.gz 8251873055 bytes
```

The downloaded compressed FASTQ file was **8,251,873,055 bytes (approximately 8.25 GB)**, matching the expected file size.

### 3.5 Allocating Computational Resources on ISAAC

To perform the FASTQ integrity check without placing unnecessary computational load on the login node, I requested an interactive allocation using the SLURM workload manager.

```bash
salloc --account=isaac-utk0505 --partition=campus --qos=campus --time=00:30:00 --cpus-per-task=1 --mem=4G
```

**Output:**

```text
salloc: Granted job allocation 6595603
salloc: Nodes clr0733 are ready for job
```

After the allocation was granted, I opened an interactive shell on the assigned compute node.

```bash
srun --jobid=6595603 --pty bash
```

The terminal prompt confirmed that I was working on compute node `clr0733`.

```text
(base) [jsomani@clr0733 raw_data]$
```

The allocation requested one CPU, 4 GB of memory, and a maximum runtime of 30 minutes.

### 3.6 FASTQ File Integrity Verification

The integrity of the downloaded compressed FASTQ file was checked using `gzip -t`.

```bash
gzip -t SRR32581918.fastq.gz && echo "FASTQ integrity check PASSED"
```

**Output:**

```text
FASTQ integrity check PASSED
```

The `gzip -t` command tests the integrity of a gzip-compressed file without extracting its contents.

The successful result indicated that the compressed FASTQ file could be decompressed without detected gzip errors.

This confirmed that the downloaded dataset was ready for the genome assembly stage.

### 3.7 Preparing for Genome Assembly

The next stage of the analysis is de novo genome assembly using **Hifiasm**, an assembler designed for PacBio HiFi sequencing reads.

Before beginning assembly, I checked whether Hifiasm was available on ISAAC.

```bash
module avail hifiasm
```

No matching module was displayed.

I also checked whether the executable was available in the current environment.

```bash
which hifiasm
```

**Output:**

```text
/usr/bin/which: no hifiasm in (...)
```

The executable was not found in the current `PATH`.

Therefore, Hifiasm needs to be made available through a suitable software environment before running the assembly.

The full genome assembly will be submitted as a SLURM batch job with appropriate computational resources.

---

## 4. Genome Assembly Using Hifiasm

*This section will be completed after Hifiasm installation and successful genome assembly.*

---

## 5. Genome Assembly Quality Assessment

*This section will include BBMap assembly statistics and Compleasm results.*

---

## 6. Structural Genome Annotation

*This section will document Helixer gene prediction and GFFRead protein extraction.*

---

## 7. Annotation Quality Assessment

*This section will include protein completeness and AGAT annotation statistics.*

---

## 8. Comparison with the Published Genome

*This section will compare the resulting assembly and annotation with the published Liriomyza sativae genome.*

---

## 9. Reflection

*This section will contain a reflection of at least 150 words discussing the workflow, challenges, results, and lessons learned, as required by the assignment.*

---

## 10. References

1. [EPP622 Test 3 – Choose Your Own Adventure](https://github.com/mestato/EPP622_2026/wiki/Test-3)

2. [EPP622 Genome Annotation Workflow](https://github.com/mestato/EPP622_2026/wiki/Genome-Annotation)

3. [ENA Sequencing Dataset SRR32581918](https://www.ebi.ac.uk/ena/browser/view/SRR32581918)

4. [NCBI BioProject PRJNA1232231](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1232231)

5. [NCBI Genome Assembly GCA_051363215.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_051363215.1/)

6. [Hifiasm GitHub Repository](https://github.com/chhylp123/hifiasm)

7. [Compleasm GitHub Repository](https://github.com/huangnengCSU/compleasm)

8. [Helixer GitHub Repository](https://github.com/weberlab-hhu/Helixer)

9. [GFFRead GitHub Repository](https://github.com/gpertea/gffread)

10. [AGAT GitHub Repository](https://github.com/NBISweden/AGAT)

