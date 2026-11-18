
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

---

## 4. Project Setup and Downloading PacBio HiFi Reads

### 4.1 Creating the working directory

Create a project directory on the ISAAC HPC cluster to organize the sequencing data, assembly outputs, annotation files, scripts, and log files.

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani

mkdir -p test3

cd test3
```

Create the following subdirectories:

```bash
mkdir -p raw_data assembly annotation compleasm stats scripts logs reference
```

The main project directory was:

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3
```

### 4.2 Retrieving sequencing metadata from ENA

Selecte publicly available PacBio HiFi sequencing data for *Liriomyza sativae*.

**SRA run accession:** SRR32581918  
**BioProject accession:** PRJNA1232231

Retrieve the sequencing metadata from the European Nucleotide Archive (ENA) using:

```bash
curl -L "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=SRR32581918&result=read_run&fields=run_accession,instrument_platform,instrument_model,library_strategy,fastq_ftp,fastq_bytes,submitted_ftp,submitted_bytes,base_count&format=tsv" -o reference/hifi_metadata.tsv
```

Examined the downloaded metadata using:

```bash
cat reference/hifi_metadata.tsv
```

The sequencing dataset was generated using the PacBio Revio platform.


### 4.3 Downloading the Sequencing Reads

Download the publicly available PacBio HiFi sequencing reads of *Liriomyza sativae* from the European Nucleotide Archive (ENA) using the ISAAC data transfer node (`dtn1`).

**Step 1: Connect to the data transfer node**

```bash
ssh dtn1
```

**Step 2: Navigate to the raw data directory**

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/test3/raw_data
```

**Step 3: Download the PacBio HiFi sequencing reads**

```bash
curl -fL --retry 5 --retry-delay 10 -C - \
"https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR325/018/SRR32581918/SRR32581918.fastq.gz" \
-o SRR32581918.fastq.gz
```

The downloaded sequencing reads were saved as `SRR32581918.fastq.gz` in the `raw_data` directory.

The `curl` options were used to follow redirects, retry failed transfers, and resume interrupted downloads.

### 4.4 Checking FASTQ File Integrity

After downloading the sequencing reads, Check the integrity of the compressed FASTQ file using:

```bash
gzip -t SRR32581918.fastq.gz && echo "FASTQ integrity check PASSED"
```

This command checks whether the gzip-compressed FASTQ file is intact before proceeding with downstream analysis.


The options used were:

- `-f`: Fail on HTTP errors.
- `-L`: Follow redirects.
- `--retry 5`: Retry a failed transfer up to five times.
- `--retry-delay 10`: Wait ten seconds between retries.
- `-C -`: Resume an interrupted download.
- `-o`: Specify the output filename.

The downloaded file was saved as:

```text
raw_data/SRR32581918.fastq.gz
```

### 4.4 Checking FASTQ file integrity

After downloading the sequencing data, I checked whether the compressed FASTQ file was valid.

```bash
gzip -t SRR32581918.fastq.gz && echo "FASTQ integrity check PASSED"
```

This command checks the integrity of the gzip-compressed file.

The sequencing data were then used for preprocessing and genome assembly.

### 4.5 Input sequencing dataset summary

| Parameter | Value |
|---|---|
| Organism | *Liriomyza sativae* |
| Sequencing platform | PacBio |
| Sequencing instrument | Revio |
| SRA accession | SRR32581918 |
| BioProject | PRJNA1232231 |
| Total reads | 1,048,649 |
| Total bases | 20,808,799,464 |
| Input format | Compressed FASTQ |
| Input filename | SRR32581918.fastq.gz |

The next step was preprocessing the downloaded reads using fastplong before performing de novo genome assembly with Hifiasm.


---

## 5. Read Preprocessing Using fastplong

### 5.1 Objective

Before genome assembly, I processed the PacBio HiFi sequencing reads using **fastplong**, a tool designed for preprocessing long-read sequencing data.

The input was the compressed FASTQ file downloaded from ENA (`SRR32581918.fastq.gz`).

I used the `--disable_quality_filtering` option to avoid discarding reads based on quality thresholds.

### 5.2 Activating the Conda Environment

I used the `assembly` Conda environment containing fastplong and other genome assembly tools.

```bash
source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh

conda activate assembly
```

### 5.3 Creating the fastplong SLURM Script

I created a SLURM batch script to run fastplong on the ISAAC HPC cluster.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=fastplong_Ls
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=/lustre/isaac24/proj/UTK0505/jsomani/test3/logs/fastplong_%j.out
#SBATCH --error=/lustre/isaac24/proj/UTK0505/jsomani/test3/logs/fastplong_%j.err

set -euo pipefail

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate assembly

PROJECT=/lustre/isaac24/proj/UTK0505/jsomani/test3

mkdir -p "$PROJECT/assembly/fastplong"

fastplong \
  --in "$PROJECT/raw_data/SRR32581918.fastq.gz" \
  --out "$PROJECT/assembly/fastplong/SRR32581918.trimmed.fastq.gz" \
  --disable_quality_filtering \
  --thread 8 \
  --json "$PROJECT/assembly/fastplong/fastplong.json" \
  --html "$PROJECT/assembly/fastplong/fastplong.html"

echo "fastplong preprocessing completed successfully."
```

### 5.4 Submitting the Job

I submitted the fastplong preprocessing script using SLURM:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

The submitted job ID was:

```text
6595809
```

To check the job status:

```bash
squeue -u $USER
```

### 5.5 Output Files

The preprocessing step generated the following files:

| Output file | Description |
|---|---|
| SRR32581918.trimmed.fastq.gz | Processed PacBio HiFi reads |
| fastplong.json | Preprocessing statistics in JSON format |
| fastplong.html | HTML preprocessing report |

The output files were stored in:

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/fastplong/
```

### 5.6 Preprocessing Results

The preprocessing results showed that the total number of reads and bases remained unchanged.

| Parameter | Before preprocessing | After preprocessing |
|---|---:|---:|
| Total reads | 1,048,649 | 1,048,649 |
| Total bases | 20,808,799,464 | 20,808,799,464 |

I also compared the decompressed raw and processed FASTQ files and confirmed that they were identical.

### 5.7 Interpretation

The fastplong preprocessing step completed successfully, but the output FASTQ contained the same reads and sequences as the original input.

This indicates that no modifications to the reads were observed under the selected preprocessing settings.

Because quality filtering was disabled, all reads were retained for genome assembly.

The resulting FASTQ file was used as input for **Hifiasm de novo genome assembly**.


---

## 6. De Novo Genome Assembly Using Hifiasm

### 6.1 Objective

After preprocessing the PacBio HiFi sequencing reads, I performed de novo genome assembly using **Hifiasm**, a genome assembler designed for highly accurate long-read sequencing data.

Hifiasm constructs an assembly graph from overlapping sequencing reads and generates contigs representing assembled genomic sequences.

For this analysis, I used Hifiasm version `0.25.0-r726`.

**Input file:**

```text
assembly/fastplong/SRR32581918.trimmed.fastq.gz
```

### 6.2 Activating the Assembly Environment

I used the same Conda environment that was used for read preprocessing.

```bash
source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh

conda activate assembly
```

### 6.3 Creating the Hifiasm SLURM Script

I created a SLURM script to run Hifiasm on the ISAAC cluster.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/02_hifiasm.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=hifiasm_Ls
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=128G
#SBATCH --time=12:00:00
#SBATCH --output=/lustre/isaac24/proj/UTK0505/jsomani/test3/logs/hifiasm_%j.out
#SBATCH --error=/lustre/isaac24/proj/UTK0505/jsomani/test3/logs/hifiasm_%j.err

set -euo pipefail

# Activate the assembly Conda environment
source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate assembly

# Set project directory
PROJECT=/lustre/isaac24/proj/UTK0505/jsomani/test3

# Create Hifiasm output directory
mkdir -p "$PROJECT/assembly/hifiasm"

# Assemble PacBio HiFi reads using Hifiasm
hifiasm \
  -o "$PROJECT/assembly/hifiasm/Ls" \
  -t 16 \
  "$PROJECT/assembly/fastplong/SRR32581918.trimmed.fastq.gz"

echo "Hifiasm genome assembly completed successfully."
```

### 6.4 Submitting the Hifiasm Job

I submitted the assembly job using:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/02_hifiasm.sh
```

The submitted SLURM job ID was:

```text
6612158
```

The job requested:

| Resource | Allocation |
|---|---|
| CPU cores | 16 |
| Memory | 128 GB |
| Maximum runtime | 12 hours |
| Partition | campus |
| Assembly software | Hifiasm |

### 6.5 Hifiasm Assembly Output

Hifiasm generated assembly graph files in GFA (Graphical Fragment Assembly) format.

The primary contig assembly graph was:

```text
assembly/hifiasm/Ls.bp.p_ctg.gfa
```

This file contains the assembled contig sequences represented as segments in the assembly graph.

For downstream analyses, the primary contig sequences were converted into FASTA format.

**FASTA output:**

```text
assembly/hifiasm/Ls.primary.fasta
```

The FASTA file was subsequently used for assembly statistics, genome completeness assessment, and structural gene prediction.

### 6.6 Initial Assembly Results

The primary assembly contained:

| Assembly parameter | Result |
|---|---:|
| Number of contigs | 1,785 |
| Total assembly length | 782,254,499 bp |
| Assembly size | 782.25 Mb |
| Longest contig | 23,382,610 bp |
| GC content | 31.56% |

The number of sequences and total length in the primary assembly FASTA were consistent with the segments extracted from the primary contig GFA.

### 6.7 Interpretation

Hifiasm generated a primary contig assembly containing 1,785 contigs with a total length of approximately 782.25 Mb.

However, the resulting assembly was substantially larger than the approximately 110.98 Mb genome size reported in the published *Liriomyza sativae* reference assembly.

The assembled genome was approximately 7.05 times larger than the published assembly.

This discrepancy suggests that the assembly requires further evaluation for possible sequence redundancy, unresolved alternative haplotypes, or other assembly artifacts. The cause cannot be determined from assembly size alone.

Therefore, I proceeded with assembly contiguity assessment using BBMap and genome completeness evaluation using Compleasm.

These analyses were necessary to assess whether the assembly represented the expected genomic content and to identify potential limitations before gene prediction.


---

## 7. Genome Assembly Statistics Using BBMap

### 7.1 Objective

After assembling the PacBio HiFi reads using Hifiasm, I evaluated the contiguity and basic characteristics of the resulting genome assembly using **BBMap's `stats.sh` utility**.

This tool calculates assembly statistics such as total assembly length, number of contigs, N50, L50, N90, maximum contig length, and GC content.

These statistics help evaluate how contiguous the assembled genome is and provide an initial indication of assembly quality.

### 7.2 Input Genome Assembly

The input for this analysis was the primary contig FASTA file generated from the Hifiasm assembly.

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/hifiasm/Ls.primary.fasta
```

### 7.3 Running BBMap Assembly Statistics

I navigated to the project directory:

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/test3
```

I used BBMap's `stats.sh` utility to calculate the assembly statistics:

```bash
stats.sh \
in=assembly/hifiasm/Ls.primary.fasta \
out=assembly/hifiasm/Ls.assembly_stats.txt
```

The command reads the assembled genome in FASTA format and calculates summary statistics for the contigs.

The output file was saved as:

```text
assembly/hifiasm/Ls.assembly_stats.txt
```

To view the results:

```bash
cat assembly/hifiasm/Ls.assembly_stats.txt
```

### 7.4 Assembly Statistics

The following results were obtained from the Hifiasm primary assembly:

| Assembly statistic | Result |
|---|---:|
| Total assembly length | 782,254,499 bp |
| Assembly size | 782.25 Mb |
| Number of contigs | 1,785 |
| N50 | 969,255 bp |
| L50 | 211 |
| N90 | 202,641 bp |
| Longest contig | 23,382,610 bp |
| GC content | 31.56% |

### 7.5 Understanding N50 and L50

**N50** is the contig length at which 50% of the total assembled genome is contained in contigs of that length or longer.

For this assembly, the N50 was **969,255 bp**, indicating that half of the total assembly length was represented by contigs at least approximately 969 kb long.

**L50** is the minimum number of the largest contigs required to account for 50% of the total assembly length.

The L50 value was **211**, meaning that the 211 largest contigs collectively represented at least half of the assembled genome.

**N90** is the contig length at which 90% of the assembly is contained in contigs of that length or longer.

The N90 value was **202,641 bp**.

### 7.6 Comparison With the Published Reference Genome

I compared the assembly statistics with the published *Liriomyza sativae* genome.

| Parameter | Published genome | My Hifiasm assembly |
|---|---:|---:|
| Assembly size | 110.98 Mb | 782.25 Mb |
| Number of contigs | 529 | 1,785 |
| Contig N50 | 1.16 Mb | 0.97 Mb |
| GC content | 31.43% | 31.56% |

The total assembly length obtained in this analysis was approximately **7.05 times larger** than the published genome.

The assembly also contained more contigs and had a slightly lower N50 than the published reference.

However, the GC content was similar between the two assemblies.

### 7.7 Interpretation

The BBMap results showed that the Hifiasm assembly contained 1,785 contigs, with an N50 of approximately 969 kb.

Although the assembly contained relatively long contigs, its total length was substantially greater than the published reference genome.

The unusually large assembly size and increased contig count suggest possible redundancy or other assembly artifacts.

Importantly, a high N50 alone does not guarantee a biologically accurate assembly, because contiguity statistics do not measure whether genomic regions are represented the correct number of times.

Therefore, I used **Compleasm with the Diptera lineage dataset** to evaluate the completeness and duplication of conserved single-copy orthologs.

This provided an additional assessment of assembly quality beyond contiguity statistics.


---

## 8. Genome Completeness Assessment Using Compleasm

### 8.1 Objective

After evaluating the assembly statistics using BBMap, I assessed the completeness of the assembled *Liriomyza sativae* genome using **Compleasm**.

Compleasm evaluates genome completeness by identifying conserved single-copy orthologs from lineage-specific BUSCO datasets.

For this analysis, I used the **Diptera (`diptera_odb12`) lineage dataset**, as *Liriomyza sativae* belongs to the order Diptera.

Compleasm classifies conserved orthologs into four categories:

- **Single-copy (S):** Complete BUSCOs detected once.
- **Duplicated (D):** Complete BUSCOs detected more than once.
- **Fragmented (F):** BUSCOs detected only partially.
- **Missing (M):** BUSCOs not detected.

### 8.2 Input Genome Assembly

The input was the primary genome assembly generated using Hifiasm.

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/hifiasm/Ls.primary.fasta
```

### 8.3 Creating the Compleasm SLURM Script

I created a SLURM script for assessing nucleotide assembly completeness.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/run_compleasm_nucleotide.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=Ls_Comp_Nuc
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=08:00:00
#SBATCH --output=/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/comp_nuc_%j.out
#SBATCH --error=/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/comp_nuc_%j.err

set -euo pipefail

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate compleasm

compleasm run \
  -a /lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/hifiasm/Ls.primary.fasta \
  -l diptera \
  -o /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_nucleotide \
  -t 8
```

### 8.4 Running Compleasm

I submitted the script using SLURM:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/run_compleasm_nucleotide.sh
```

The analysis used eight CPU cores and the Diptera lineage dataset.

### 8.5 Examining the Compleasm Results

After the analysis completed, I examined the summary file:

```bash
cat /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_nucleotide/summary.txt
```

The summary provided the percentages and counts of single-copy, duplicated, fragmented, and missing BUSCOs.

### 8.6 Nucleotide Compleasm Results

The results obtained using the Diptera ODB12 dataset were:

| BUSCO category | Number | Percentage |
|---|---:|---:|
| Complete single-copy (S) | 41 | 0.81% |
| Complete duplicated (D) | 4,783 | 94.41% |
| Fragmented (F) | 35 | 0.69% |
| Missing (M) | 207 | 4.09% |
| **Total BUSCO groups** | **5,066** | **100%** |

**Total complete BUSCOs = Single-copy + Duplicated**

```text
Complete BUSCOs = 0.81% + 94.41%
                = 95.22%
```

Therefore, the genome assembly contained **95.22% complete BUSCOs**.

### 8.7 Investigating BUSCO Duplication

Although the assembly showed high BUSCO completeness, the majority of complete BUSCOs were classified as duplicated.

To investigate this further, I examined the detailed Compleasm output:

```bash
less /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_nucleotide/diptera_odb12/full_table.tsv
```

The detailed analysis showed:

| Parameter | Result |
|---|---:|
| Duplicated BUSCO groups | 4,783 |
| Mean distinct contigs per duplicated BUSCO group | 6.89 |
| Maximum distinct contigs for a duplicated BUSCO group | 16 |
| BUSCO groups found on at least five contigs | 4,088 |

I also examined whether the assembly contained identical contig sequences. No exact duplicate contigs were identified among the 1,785 assembled sequences.

However, the absence of identical contigs does not rule out substantial sequence redundancy because related contigs may differ in sequence while representing overlapping genomic regions.

### 8.8 Interpretation

The Compleasm analysis showed that the Hifiasm assembly recovered approximately **95.22% of the conserved Diptera BUSCO groups**, suggesting that most of the expected conserved gene content was present.

However, only 0.81% of BUSCOs were classified as complete single-copy, whereas 94.41% were classified as complete duplicated.

This unusually high duplication rate indicates a major limitation in the assembly.

The result is consistent with the unexpectedly large assembly size of 782.25 Mb compared with the published genome size of approximately 110.98 Mb.

Possible explanations include redundant genomic sequences, unresolved alternative haplotypes, or other assembly-related artifacts. Further investigation would be required to determine the exact cause.

Importantly, **95.22% BUSCO completeness does not mean that the assembly is 95.22% accurate**. BUSCO completeness measures the recovery of conserved orthologs, while the duplication results indicate that many of these orthologs were represented multiple times.

Thus, although the assembly recovered most conserved gene content, the high duplication rate suggests that the assembly should not be considered a high-quality, nonredundant representation of the genome without further refinement.

The assembly was subsequently used for structural gene prediction using Helixer, while keeping these limitations in mind.


---

## 9. Structural Gene Prediction Using Helixer

### 9.1 Objective

After evaluating genome completeness using Compleasm, I performed structural gene prediction using **Helixer**.

Helixer is a deep learning-based gene annotation tool that predicts gene structures directly from genomic DNA sequences.

The objective was to identify protein-coding gene models, including their associated mRNA, exon, and coding sequence (CDS) features.

For this analysis, I used the **invertebrate model** because *Liriomyza sativae* belongs to the insect order Diptera.

### 9.2 Input Genome Assembly

The primary genome assembly generated by Hifiasm was used as the input for Helixer.

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/hifiasm/Ls.primary.fasta
```

The assembly contained:

| Parameter | Value |
|---|---:|
| Total assembly length | 782.25 Mb |
| Number of contigs | 1,785 |
| GC content | 31.56% |
| Nucleotide BUSCO completeness | 95.22% |

### 9.3 Downloading the Helixer Apptainer Container

I used **Apptainer** to run Helixer on the ISAAC cluster.

First, I created a SLURM script to download the Helixer container image.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/03_helixer_download.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=helixer_download
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=/lustre/isaac24/proj/UTK0505/jsomani/test3/logs/helixer_download_%j.out
#SBATCH --error=/lustre/isaac24/proj/UTK0505/jsomani/test3/logs/helixer_download_%j.err

set -euo pipefail

PROJECT=/lustre/isaac24/proj/UTK0505/jsomani/test3

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

mkdir -p "$PROJECT/annotation/helixer" \
         "$PROJECT/annotation/helixer/cache" \
         "$PROJECT/annotation/helixer/tmp"

export APPTAINER_CACHEDIR="$PROJECT/annotation/helixer/cache"
export APPTAINER_TMPDIR="$PROJECT/annotation/helixer/tmp"

cd "$PROJECT/annotation/helixer"

apptainer pull helixer-docker_latest.sif \
  docker://quay.io/biocontainers/helixer-docker:helixer_v0.3.2_cuda_11.8.0-cudnn8

echo "Helixer container downloaded successfully."

ls -lh helixer-docker_latest.sif
```

I submitted the script using:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/03_helixer_download.sh
```

The completed download produced the following container image:

```text
annotation/helixer/helixer-docker_latest.sif
```

This container provided the software environment required to execute Helixer.

### 9.4 Creating the Helixer Gene Prediction Script

Next, I created a separate script to run structural gene prediction.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/run_helixer.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=helixer_Ls
#SBATCH --output=helixer_%j.out
#SBATCH --error=helixer_%j.err
#SBATCH --time=24:00:00
#SBATCH --cpus-per-task=8
#SBATCH --mem=64G

cd /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer

mkdir -p tmp

apptainer exec \
  --bind /lustre/isaac24/proj/UTK0505:/lustre/isaac24/proj/UTK0505 \
  helixer-docker_latest.sif \
  Helixer.py \
  --fasta-path /lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/hifiasm/Ls.primary.fasta \
  --gff-output-path /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/Ls.helixer.gff3 \
  --lineage invertebrate \
  --model-filepath /nfs/home/jsomani/.local/share/Helixer/models/invertebrate/invertebrate_v0.3_m_0100.h5 \
  --subsequence-length 213840 \
  --temporary-dir /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/tmp \
  --compression lzf \
  --batch-size 8
```

### 9.5 Running Helixer

I ran Helixer using the invertebrate model to predict gene structures from the assembled genome.

The analysis used the following parameters:

| Parameter | Value |
|---|---|
| Input genome | Ls.primary.fasta |
| Annotation tool | Helixer |
| Model lineage | invertebrate |
| Model file | invertebrate_v0.3_m_0100.h5 |
| Subsequence length | 213,840 |
| Batch size | 8 |
| CPU allocation | 8 |
| Memory allocation | 64 GB |
| Maximum runtime | 24 hours |
| Output format | GFF3 |

The predicted gene structures were written to:

```text
annotation/helixer/Ls.helixer.gff3
```

### 9.6 Helixer Annotation Output

Helixer produced a GFF3 file containing the predicted genomic features.

GFF3 (General Feature Format version 3) is a tab-delimited format used to describe genomic annotations such as genes, transcripts, exons, and coding sequences.

The annotation contained the following feature counts:

| Genomic feature | Number |
|---|---:|
| Genes | 92,839 |
| mRNA transcripts | 92,839 |
| Exons | 454,450 |
| CDS segments | 413,187 |

The predicted annotation contained one mRNA model per gene.

The number of exons and CDS segments was greater than the number of genes because individual genes can contain multiple exons and coding segments.

### 9.7 Comparison With the Published Genome

I compared the number of predicted genes with the published *Liriomyza sativae* genome annotation.

| Parameter | Published genome | My Helixer annotation |
|---|---:|---:|
| Predicted genes | Approximately 10,312 | 92,839 |
| Genome size | 110.98 Mb | 782.25 Mb |

The number of predicted genes in my assembly was approximately **nine times higher** than the published gene count.

This difference is consistent with the unusually large assembly size and high duplicated BUSCO percentage identified during the assembly quality assessment.

### 9.8 Interpretation

Helixer predicted 92,839 genes from the Hifiasm primary assembly.

However, this gene count was substantially higher than the approximately 10,312 genes reported in the published *Liriomyza sativae* genome.

The elevated number of predicted genes may reflect redundant genomic sequences in the assembly, which could cause the same or similar genes to be predicted multiple times.

This interpretation is supported by the nucleotide Compleasm results, which identified 94.41% duplicated BUSCOs.

However, the results do not establish that every additional gene model is redundant. Some models may also represent fragmented, incorrect, or otherwise unsupported predictions.

Therefore, the high number of predicted genes should not be interpreted as evidence that the genome contains substantially more genes than previously reported.

Additional assembly refinement and annotation validation would be required to obtain a reliable nonredundant gene set.

The Helixer GFF3 annotation was subsequently used to extract predicted protein sequences using GFFREAD.


---

## 10. Extracting Predicted Protein Sequences Using GFFREAD

### 10.1 Objective

After predicting gene structures using Helixer, I extracted the corresponding protein sequences using **GFFREAD**.

GFFREAD is a utility for processing GFF/GTF annotation files and extracting transcript or protein sequences from a reference genome.

The objective of this step was to translate the predicted coding sequences (CDS) into amino acid sequences for downstream protein completeness assessment.

### 10.2 Input Files

Two input files were required:

1. **Genome assembly:** `Ls.primary.fasta`
2. **Helixer gene annotation:** `Ls.helixer.gff3`

The files were located at:

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/assembly/hifiasm/Ls.primary.fasta

/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/Ls.helixer.gff3
```

The genome FASTA provided the nucleotide sequences, while the GFF3 annotation specified the locations and structures of the predicted genes.

### 10.3 Extracting Protein Sequences

I navigated to the project directory:

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/test3
```

I used GFFREAD to extract the predicted protein sequences:

```bash
gffread \
  annotation/helixer/Ls.helixer.gff3 \
  -g assembly/hifiasm/Ls.primary.fasta \
  -y annotation/helixer/Ls.proteins.faa
```

**Explanation of parameters:**

- `annotation/helixer/Ls.helixer.gff3`: Input gene annotation file.
- `-g`: Specifies the reference genome FASTA.
- `-y`: Writes translated protein sequences in FASTA format.

The output file was:

```text
annotation/helixer/Ls.proteins.faa
```

### 10.4 Verifying the Protein FASTA File

I counted the number of protein sequences in the output FASTA file using:

```bash
grep -c "^>" annotation/helixer/Ls.proteins.faa
```

**Result:**

```text
92839
```

The file contained **92,839 predicted protein sequences**.

I also inspected the beginning of the FASTA file using:

```bash
head annotation/helixer/Ls.proteins.faa
```

Each protein sequence was represented by a FASTA header followed by its predicted amino acid sequence.

### 10.5 Protein Extraction Results

| Parameter | Result |
|---|---:|
| Input annotation | Ls.helixer.gff3 |
| Input genome | Ls.primary.fasta |
| Extraction tool | GFFREAD |
| Output file | Ls.proteins.faa |
| Predicted protein sequences | 92,839 |
| Output format | Protein FASTA (.faa) |

The number of protein sequences matched the number of mRNA models predicted by Helixer.

### 10.6 Interpretation

GFFREAD successfully generated 92,839 predicted protein sequences from the Helixer gene annotation.

The matching numbers of transcripts and protein sequences indicate that one protein sequence was extracted for each annotated transcript.

However, successful sequence extraction does not independently confirm that all predicted proteins represent biologically valid genes.

The unusually high number of predicted proteins may reflect the redundancy previously identified in the genome assembly.

Therefore, I used **Compleasm with the Diptera lineage dataset** to evaluate how well the predicted protein set recovered conserved orthologs and to examine the extent of protein-level duplication.


---

## 11. Protein Completeness Assessment Using Compleasm

### 11.1 Objective

After extracting the predicted protein sequences using GFFREAD, I evaluated the completeness of the predicted protein set using **Compleasm**.

While the previous Compleasm analysis assessed conserved orthologs in the assembled genome, this analysis evaluated the proteins predicted by Helixer.

The objective was to determine whether the predicted protein sequences contained the expected conserved Diptera orthologs and to compare protein-level completeness with nucleotide-level completeness.

I used the **Diptera lineage dataset (`diptera_odb12`)** for consistency with the nucleotide assembly assessment.

### 11.2 Input Protein Sequences

The input was the protein FASTA file generated using GFFREAD.

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/Ls.proteins.faa
```

The file contained **92,839 predicted protein sequences**.

### 11.3 Creating the Compleasm Protein SLURM Script

I created a SLURM script to evaluate the predicted proteins.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/run_compleasm.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=Ls_Compleasm
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=08:00:00
#SBATCH --output=/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_%j.out
#SBATCH --error=/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_%j.err

set -euo pipefail

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate compleasm

compleasm protein \
  -p /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/Ls.proteins.faa \
  -l diptera \
  -o /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_proteins \
  -t 8
```

### 11.4 Running Compleasm on the Protein Sequences

I submitted the SLURM script using:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/run_compleasm.sh
```

The analysis used eight CPU cores and the Diptera lineage dataset.

The results were saved in:

```text
annotation/compleasm_proteins/
```

### 11.5 Examining the Compleasm Results

After the analysis completed, I examined the summary file using:

```bash
cat /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/compleasm_proteins/summary.txt
```

The summary classified conserved orthologs into complete single-copy, complete duplicated, fragmented, and missing categories.

### 11.6 Protein Compleasm Results

The following results were obtained:

| BUSCO category | Number | Percentage |
|---|---:|---:|
| Complete single-copy (S) | 19 | 0.37% |
| Complete duplicated (D) | 4,812 | 94.97% |
| Fragmented (F) | 40 | 0.79% |
| Missing (M) | 196 | 3.87% |
| **Total BUSCO groups** | **5,067** | **100%** |

**Total complete BUSCOs = Single-copy + Duplicated**

```text
Complete BUSCOs = 0.37% + 94.97%
                = 95.34%
```

Therefore, the predicted protein set contained **95.34% complete BUSCOs**.

However, most complete BUSCOs were classified as duplicated.

### 11.7 Comparison of Nucleotide and Protein Completeness

I compared the Compleasm results obtained from the assembled genome and the predicted protein sequences.

| BUSCO category | Nucleotide assembly | Predicted proteins |
|---|---:|---:|
| Complete single-copy (S) | 0.81% | 0.37% |
| Complete duplicated (D) | 94.41% | 94.97% |
| **Total complete (S + D)** | **95.22%** | **95.34%** |
| Fragmented (F) | 0.69% | 0.79% |
| Missing (M) | 4.09% | 3.87% |
| Total BUSCO groups | 5,066 | 5,067 |

The protein completeness was slightly higher than nucleotide completeness, with a difference of **0.12 percentage points**.

Both analyses recovered approximately 95% of the conserved Diptera BUSCO groups.

However, the proportion of duplicated BUSCOs was extremely high in both datasets.

### 11.8 Interpretation

The protein Compleasm analysis identified 95.34% complete BUSCOs, indicating that the predicted protein set recovered most of the conserved orthologs expected for Diptera.

This result was similar to the nucleotide assembly completeness of 95.22%.

The similarity suggests that Helixer successfully predicted protein sequences corresponding to many conserved genes present in the assembly.

However, 94.97% of the BUSCO groups in the protein analysis were classified as duplicated, compared with 94.41% in the nucleotide analysis.

This indicates that the high duplication observed at the genome assembly level was also reflected in the predicted protein set.

The results are consistent with the unusually large genome assembly (782.25 Mb) and the high number of predicted genes (92,839).

Although the protein set showed high completeness, the extensive duplication limits its reliability as a nonredundant gene annotation.

The completeness percentages should therefore be interpreted alongside the duplication results rather than considered independently.

Overall, the analysis demonstrated that most conserved Diptera gene content was recovered, but additional assembly refinement and gene annotation validation would be required to reduce redundancy and improve the biological reliability of the predicted gene set.

The next step was to examine the structural characteristics of the predicted gene annotation using AGAT.


---

## 12. Gene Annotation Statistics Using AGAT

### 12.1 Objective

After evaluating the completeness of the predicted protein sequences using Compleasm, I analyzed the structural characteristics of the Helixer gene annotation using **AGAT (Another Gff Analysis Toolkit)**.

AGAT provides tools for processing and analyzing GFF/GTF annotation files. I used `agat_sp_statistics.pl` to calculate summary statistics for the predicted genes, transcripts, exons, and coding sequences.

The objective was to examine the number and structural characteristics of the predicted genes and compare the annotation with the published *Liriomyza sativae* genome.

### 12.2 Input Annotation File

The input was the GFF3 annotation generated by Helixer:

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/Ls.helixer.gff3
```

This file contained the predicted gene structures, including gene, mRNA, exon, and CDS features.

### 12.3 Creating the AGAT SLURM Script

I created a SLURM script to calculate annotation statistics.

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/run_agat.sh
```

The script contained:

```bash
#!/bin/bash
#SBATCH --job-name=Ls_AGAT
#SBATCH --account=isaac-utk0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --cpus-per-task=2
#SBATCH --mem=16G
#SBATCH --time=04:00:00
#SBATCH --output=/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/agat_%j.out
#SBATCH --error=/lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/agat_%j.err

set -euo pipefail

source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate agat

agat_sp_statistics.pl \
  --gff /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/helixer/Ls.helixer.gff3 \
  -o /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/Ls.agat_stats.txt
```

### 12.4 Running AGAT

I submitted the script using SLURM:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/run_agat.sh
```

The job requested:

| Resource | Allocation |
|---|---|
| CPU cores | 2 |
| Memory | 16 GB |
| Maximum runtime | 4 hours |
| Conda environment | agat |
| Input format | GFF3 |

### 12.5 Examining the AGAT Output

The annotation statistics were saved in:

```text
annotation/Ls.agat_stats.txt
```

I examined the results using:

```bash
cat /lustre/isaac24/proj/UTK0505/jsomani/test3/annotation/Ls.agat_stats.txt
```

### 12.6 Gene Annotation Statistics

The following statistics were obtained:

| Annotation parameter | Result |
|---|---:|
| Total genes | 92,839 |
| Total mRNA transcripts | 92,839 |
| CDS models | 92,839 |
| Total exons | 454,450 |
| Total CDS segments | 413,187 |
| Single-exon genes | 12,179 |
| Mean exons per mRNA | 4.9 |
| Mean gene length | 4,549 bp |
| Median gene length | 2,142 bp |
| Overlapping genes | 10,445 |

### 12.7 Interpretation of Gene Structure

The AGAT results showed that Helixer predicted **92,839 genes and 92,839 mRNA transcripts**, indicating that the annotation contained one transcript model per gene.

A total of 454,450 exons were identified, with an average of approximately 4.9 exons per mRNA.

Additionally, 12,179 genes were classified as single-exon genes, while the remaining predicted genes contained multiple exons.

The mean gene length was 4,549 bp, whereas the median gene length was 2,142 bp.

The higher mean compared with the median suggests that the gene length distribution was influenced by longer predicted genes.

AGAT also reported 10,445 overlapping genes, indicating that some predicted gene intervals overlapped other gene intervals.

However, overlapping genes are not necessarily annotation errors because overlapping gene structures can occur naturally. Further investigation would be needed to determine whether individual overlaps represent valid gene structures or annotation artifacts.

### 12.8 Comparison With the Published Genome

I compared the total number of predicted genes with the published *Liriomyza sativae* genome annotation.

| Parameter | Published genome | My annotation |
|---|---:|---:|
| Genome size | 110.98 Mb | 782.25 Mb |
| Predicted genes | Approximately 10,312 | 92,839 |
| Annotation tool | Published annotation pipeline | Helixer |

The number of predicted genes was approximately **nine times higher** than the published reference annotation.

This substantial difference was consistent with the unusually large assembly size and the high proportion of duplicated BUSCOs observed during Compleasm analysis.

### 12.9 Overall Interpretation

The AGAT analysis provided a summary of the structural features predicted by Helixer, including gene counts, exon counts, transcript numbers, and gene lengths.

Although the annotation contained a large number of predicted genes, the unusually high gene count suggests that the annotation may have been affected by the redundancy present in the genome assembly.

The nucleotide Compleasm analysis identified 94.41% duplicated BUSCOs, while the protein Compleasm analysis identified 94.97% duplicated BUSCOs.

Together, these results suggest that redundant genomic regions may have contributed to the prediction of multiple gene models representing similar genomic content.

However, the exact contribution of assembly redundancy to the elevated gene count cannot be determined without additional sequence comparisons and annotation validation.

Therefore, the predicted gene set should be considered preliminary rather than a validated, nonredundant genome annotation.

The final step was to summarize the genome assembly and annotation results, compare nucleotide and protein completeness, and reflect on the limitations and challenges encountered during the analysis.


---

## 13. Summary of Genome Assembly and Annotation Results

The complete bioinformatics workflow included PacBio HiFi read preprocessing, de novo genome assembly, assembly quality assessment, structural gene prediction, protein sequence extraction, and annotation statistics.

### 13.1 Summary of Results

| Analysis | Tool | Result |
|---|---|---|
| Sequencing data | ENA | 1,048,649 PacBio HiFi reads |
| Total sequencing bases | ENA | 20.81 Gb |
| Read preprocessing | fastplong | All reads retained |
| Genome assembly | Hifiasm | 782.25 Mb |
| Number of contigs | BBMap | 1,785 |
| Contig N50 | BBMap | 969,255 bp |
| Contig L50 | BBMap | 211 |
| Longest contig | BBMap | 23.38 Mb |
| GC content | BBMap | 31.56% |
| Nucleotide completeness | Compleasm | 95.22% |
| Nucleotide duplicated BUSCOs | Compleasm | 94.41% |
| Predicted genes | Helixer | 92,839 |
| Predicted transcripts | Helixer | 92,839 |
| Predicted proteins | GFFREAD | 92,839 |
| Protein completeness | Compleasm | 95.34% |
| Protein duplicated BUSCOs | Compleasm | 94.97% |
| Total exons | AGAT | 454,450 |
| Mean exons per transcript | AGAT | 4.9 |

### 13.2 Comparison of Nucleotide and Protein Completeness

Compleasm was used to evaluate both the assembled genome and the predicted protein sequences using the Diptera lineage dataset.

| BUSCO category | Genome assembly | Predicted proteins |
|---|---:|---:|
| Complete single-copy | 0.81% | 0.37% |
| Complete duplicated | 94.41% | 94.97% |
| **Total complete** | **95.22%** | **95.34%** |
| Fragmented | 0.69% | 0.79% |
| Missing | 4.09% | 3.87% |
| Total BUSCO groups | 5,066 | 5,067 |

Both analyses recovered approximately 95% of the expected conserved Diptera orthologs.

However, the vast majority of complete BUSCOs were classified as duplicated.

The difference between nucleotide and protein completeness was only 0.12 percentage points, suggesting that many conserved orthologs recovered in the genome were also represented in the predicted protein set.

Nevertheless, the high duplication levels indicate that completeness alone is insufficient to evaluate the quality of this assembly and annotation.

---

## 14. Discussion

### 14.1 Comparison With the Published Genome

I compared my Hifiasm assembly and Helixer annotation with the published *Liriomyza sativae* genome.

| Parameter | Published genome | My analysis |
|---|---:|---:|
| Genome size | 110.98 Mb | 782.25 Mb |
| Number of contigs | 529 | 1,785 |
| Contig N50 | 1.16 Mb | 0.97 Mb |
| GC content | 31.43% | 31.56% |
| Predicted genes | Approximately 10,312 | 92,839 |

My assembly was approximately 7.05 times larger than the published reference genome, and the number of predicted genes was approximately nine times higher.

Although the GC content was similar between the two assemblies, the substantial differences in assembly length, contig count, and gene count suggest that the Hifiasm assembly requires further refinement.

### 14.2 High BUSCO Completeness but Extensive Duplication

One of the most important findings was the combination of high BUSCO completeness and extremely high BUSCO duplication.

The nucleotide assembly contained 95.22% complete BUSCOs, but 94.41% of BUSCO groups were duplicated.

Similarly, the predicted protein set contained 95.34% complete BUSCOs, with 94.97% duplicated.

These results indicate that most conserved Diptera orthologs were recovered, but many were represented more than once.

The high duplication is consistent with the unexpectedly large assembly size.

Potential explanations include redundant assembled sequences, unresolved alternative haplotypes, or other assembly artifacts.

However, additional analyses would be required to identify the exact cause.

Importantly, the duplicated BUSCO percentage represents the proportion of conserved ortholog groups classified as duplicated, not the percentage of the genome that is duplicated.

### 14.3 Effect on Gene Prediction

Helixer predicted 92,839 genes, considerably more than the approximately 10,312 genes reported in the published reference.

The elevated gene count may be related to redundancy in the assembly, which could result in multiple gene predictions from similar genomic regions.

The AGAT statistics also showed 454,450 exons and an average of 4.9 exons per transcript.

Although these statistics describe the structural characteristics of the annotation, they do not independently establish the biological validity of the predicted genes.

A more reliable annotation would require further assembly evaluation, possible redundancy reduction, and validation of predicted gene structures.

### 14.4 Limitations and Potential Improvements

The major limitation of this analysis was the unexpectedly large assembly size and extensive duplication of conserved orthologs.

Possible improvements for future analysis include:

1. Re-examining the Hifiasm assembly graph and assembly parameters.
2. Investigating alternative haplotypes and redundant contigs.
3. Comparing assembled contigs with the published reference genome.
4. Evaluating sequencing read coverage across the assembly.
5. Screening for possible contamination or other non-target sequences.
6. Repeating gene prediction after improving the assembly.
7. Reassessing BUSCO completeness and duplication after refinement.

These analyses could help determine why the assembly was substantially larger than expected and whether a more accurate, nonredundant assembly could be generated.

---

## 15. Conclusion

In this project, I performed de novo genome assembly and structural gene annotation of *Liriomyza sativae* using publicly available PacBio HiFi sequencing data.

The Hifiasm assembly contained 1,785 contigs with a total length of 782.25 Mb and an N50 of approximately 969 kb.

Compleasm identified 95.22% complete BUSCOs in the nucleotide assembly, while the predicted protein set contained 95.34% complete BUSCOs.

Helixer predicted 92,839 genes, and GFFREAD successfully extracted 92,839 protein sequences.

However, the assembly was substantially larger than the published genome, and both nucleotide and protein analyses showed extensive BUSCO duplication.

These findings indicate that the assembly recovered most conserved gene content but likely contains substantial redundancy or other assembly artifacts.

Overall, this project demonstrated the importance of evaluating genome assembly and annotation quality using multiple complementary metrics rather than relying on completeness or contiguity statistics alone.

---

## 16. Reflection

This project gave me practical experience in performing genome assembly and annotation using publicly available PacBio HiFi sequencing data. Although I had previously worked with bioinformatics tools for transcriptomic analysis, assembling and annotating a genome from long-read sequencing data was a different learning experience.

One of the main challenges was understanding the different file formats and outputs generated during the workflow, particularly the Hifiasm assembly graph, genome FASTA files, GFF3 annotations, and predicted protein sequences. I also gained experience using SLURM scripts, Conda environments, and Apptainer containers on the ISAAC HPC cluster.

The most interesting finding was that my assembly showed high BUSCO completeness but extremely high duplication. Initially, a completeness value above 95% appeared promising. However, comparing the results with the published reference genome helped me recognize that high completeness does not necessarily indicate a high-quality assembly.

The genome size was approximately seven times larger than expected, and the number of predicted genes was also substantially higher than the published annotation. These results highlighted the importance of critically evaluating bioinformatics outputs rather than assuming that successful software execution produces biologically reliable results.

If I repeated this analysis, I would investigate the assembly graph, read coverage, and possible redundant contigs before proceeding with gene prediction. I would also compare the assembly more extensively with the published reference.

Overall, this assignment improved my understanding of genome assembly, structural annotation, completeness assessment, and the importance of interpreting computational results in their biological context.

---

## 17. References and Resources

### Sequencing Dataset

**NCBI SRA:** SRR32581918  
https://www.ncbi.nlm.nih.gov/sra/SRR32581918

**NCBI BioProject:** PRJNA1232231  
https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1232231

**European Nucleotide Archive:**  
https://www.ebi.ac.uk/ena/browser/view/SRR32581918

### Published Genome

Chen et al. (2025). *Scientific Data*.

DOI: https://doi.org/10.1038/s41597-025-05747-6

### Bioinformatics Tools

**Hifiasm:**  
https://github.com/chhylp123/hifiasm

**BBMap:**  
https://github.com/BioInfoTools/BBMap

**Compleasm:**  
https://github.com/huangnengCSU/compleasm

**Helixer:**  
https://github.com/weberlab-hhu/Helixer

**GFFREAD:**  
https://github.com/gpertea/gffread

**AGAT:**  
https://github.com/NBISweden/AGAT

**EPP622 Genome Annotation Assignment:**  
https://github.com/mestato/EPP622_2026/wiki/Genome-Annotation










