
# EPP622 Test 3: Genome Assembly and Annotation of *Liriomyza sativae*

**Student:** Jigyasa Somani  
**Course:** EPP622 – Bioinformatics Applications  
**Institution:** University of Tennessee, Knoxville  
**Assignment:** Test 3 – Choose Your Own Adventure  
**Selected Track:** Genome Annotation  
**Organism:** *Liriomyza sativae* (vegetable leafminer)  
**Computing Platform:** ISAAC High-Performance Computing Cluster

---

# 1. Introduction

Genome assembly and annotation are important components of modern bioinformatics and genomics. Genome assembly involves reconstructing genomic sequences from sequencing reads, whereas genome annotation identifies biologically meaningful features such as genes, exons, introns, and protein-coding regions.

For this assignment, I selected *Liriomyza sativae*, commonly known as the vegetable leafminer, an agriculturally important insect pest belonging to the order Diptera and family Agromyzidae.

The larvae feed inside plant leaves, producing characteristic mines that damage leaf tissues and reduce the photosynthetic area of the plant. This species is relevant to agricultural pest management because it attacks a variety of economically important crops.

I selected this organism because of its relevance to insect genomics and the availability of publicly accessible PacBio HiFi sequencing data.

The published genome is approximately 110.98 Mb, making it a potentially manageable dataset for a course-based genome assembly and annotation project.

The analysis follows the EPP622 Genome Annotation course wiki.

## 1.1 Objectives

The objectives of this project are:

1. Select an agriculturally important insect genome.
2. Obtain publicly available PacBio HiFi sequencing reads.
3. Organize the analysis on the ISAAC HPC cluster.
4. Verify the downloaded sequencing data.
5. Perform de novo genome assembly using Hifiasm.
6. Evaluate genome assembly statistics using BBMap.
7. Assess genome completeness using Compleasm.
8. Perform structural gene prediction using Helixer.
9. Extract predicted protein sequences using GFFRead.
10. Evaluate annotation completeness and gene statistics.
11. Compare the results with the published genome assembly.

---

# 2. Dataset Selection

## 2.1 Selected Organism

The selected organism was *Liriomyza sativae*.

The following criteria were considered when selecting the dataset:

- Agricultural importance of the species.
- Availability of PacBio HiFi sequencing reads.
- Relatively compact genome size.
- Availability of a published genome assembly.
- Suitability for genome assembly and annotation using the course workflow.

## 2.2 Sequencing Dataset Information

| Parameter | Information |
|---|---|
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
| Approximate published genome size | 110.98 Mb |
| Data source | European Nucleotide Archive |

The PacBio HiFi sequencing dataset `SRR32581918` was selected as the primary input for de novo genome assembly.

The Hi-C dataset was identified but has not been downloaded or analyzed in the completed workflow.

---

# 3. Setting Up the Project on ISAAC

## 3.1 Creating the Main Project Directory

The analysis was organized within the ISAAC project filesystem.

The main project directory was:

```text
/lustre/isaac24/proj/UTK0505/jsomani/test3
```

The following commands reproduce the project directory setup.

**Command 1: Navigate to the project location**

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani
```

**Command 2: Create the Test 3 directory**

```bash
mkdir -p test3
```

**Command 3: Enter the project directory**

```bash
cd test3
```

The `mkdir -p` command creates the directory if it does not already exist.

## 3.2 Creating the Analysis Subdirectories

To organize the workflow, separate directories were established for raw data, assembly, annotation, quality assessment, scripts, logs, and reference information.

**Commands reproducing the directory structure:**

```bash
mkdir -p raw_data
mkdir -p assembly
mkdir -p annotation
mkdir -p compleasm
mkdir -p stats
mkdir -p scripts
mkdir -p logs
mkdir -p reference
```

Alternatively, these directories can be created using a single command:

```bash
mkdir -p raw_data assembly annotation compleasm stats scripts logs reference
```

The resulting directory structure was:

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

### Purpose of Each Directory

| Directory | Purpose |
|---|---|
| `raw_data/` | Stores raw PacBio HiFi sequencing reads |
| `assembly/` | Stores genome assembly files |
| `annotation/` | Stores gene prediction and protein files |
| `compleasm/` | Stores completeness assessment results |
| `stats/` | Stores assembly and annotation statistics |
| `scripts/` | Stores reproducible computational scripts |
| `logs/` | Stores SLURM output and error logs |
| `reference/` | Stores metadata and reference information |

Organizing the files in separate directories helps maintain reproducibility and makes it easier to identify inputs and outputs from different analysis stages.

## 3.3 Recording Dataset Metadata

The sequencing dataset was identified using its public accession information.

The project metadata file was stored at:

```text
reference/hifi_metadata.tsv
```

The file was intended to record important information about the selected sequencing dataset, including its accession and data source.

The original command and exact file contents are not available in the current terminal transcript.

A reproducible command for inspecting the metadata file is:

```bash
cat reference/hifi_metadata.tsv
```

---

# 4. Downloading PacBio HiFi Sequencing Data

## 4.1 Navigating to the Raw Data Directory

Before downloading the sequencing data, I navigated to the `raw_data` directory.

**Command:**

```bash
cd /lustre/isaac24/proj/UTK0505/jsomani/test3/raw_data
```

This ensured that the downloaded FASTQ file would be saved in the appropriate project location.

## 4.2 Downloading the FASTQ File from ENA

The PacBio HiFi sequencing reads were downloaded from the European Nucleotide Archive using `curl`.

**Command:**

```bash
curl -fL --retry 5 --retry-delay 10 -C - "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR325/018/SRR32581918/SRR32581918.fastq.gz" -o SRR32581918.fastq.gz
```

### Explanation of the Command

| Option | Description |
|---|---|
| `curl` | Downloads data from a remote server |
| `-f` | Reports HTTP transfer errors |
| `-L` | Follows URL redirects |
| `--retry 5` | Retries the download up to five times after temporary failures |
| `--retry-delay 10` | Waits ten seconds between retries |
| `-C -` | Resumes an interrupted download |
| `-o` | Specifies the downloaded filename |

The `-C -` option was useful because the sequencing dataset was several gigabytes in size. If the transfer was interrupted, the download could resume instead of restarting from the beginning.

**Download result:**

The transfer completed successfully.

The downloaded file was stored as:

```text
raw_data/SRR32581918.fastq.gz
```

---

# 5. Verifying the Downloaded FASTQ File

## 5.1 Checking File Size

After the download completed, I checked the file size using the Linux `stat` command.

**Command:**

```bash
stat -c '%n %s bytes' SRR32581918.fastq.gz
```

**Actual output:**

```text
SRR32581918.fastq.gz 8251873055 bytes
```

The downloaded file size was **8,251,873,055 bytes**, approximately **8.25 GB**.

This matched the expected file size for the sequencing dataset.

The `stat` command was used because it provides the exact file size in bytes.

### Interpretation

Matching the expected file size provided evidence that the transfer was complete.

However, file size alone does not guarantee that the compressed file is free from corruption. Therefore, a gzip integrity test was performed.

---

# 6. Allocating Computational Resources on ISAAC

## 6.1 Why SLURM Was Used

The downloaded FASTQ file was approximately 8.25 GB in compressed format.

Testing its integrity requires reading and decompressing the file.

To avoid running this computational operation directly on the login node, I requested an interactive allocation using SLURM.

SLURM is the workload manager used by ISAAC to allocate computational resources and schedule jobs.

## 6.2 Initial SLURM Account Checks

Initial attempts to request computational resources encountered account configuration errors.

An attempted allocation using the project account identifier `UTK0505` was unsuccessful.

To investigate the available account associations, I used:

```bash
sacctmgr show associations user=$USER format=Account,Partition,QOS
```

The command displays SLURM associations for the current user.

The output included the account prefix:

```text
isaac-utk...
```

The available quality-of-service information included:

```text
campus
```

The account used for the successful allocation was:

```text
isaac-utk0505
```

## 6.3 Requesting an Interactive Allocation

I requested one CPU, 4 GB of memory, and a maximum runtime of 30 minutes.

**Command:**

```bash
salloc --account=isaac-utk0505 --partition=campus --qos=campus --time=00:30:00 --cpus-per-task=1 --mem=4G
```

### Explanation of SLURM Parameters

| Parameter | Description |
|---|---|
| `salloc` | Requests an interactive resource allocation |
| `--account=isaac-utk0505` | Specifies the project allocation account |
| `--partition=campus` | Selects the campus partition |
| `--qos=campus` | Specifies the quality-of-service setting |
| `--time=00:30:00` | Requests a maximum runtime of 30 minutes |
| `--cpus-per-task=1` | Requests one CPU |
| `--mem=4G` | Requests 4 GB of memory |

### Actual SLURM Output

```text
salloc: --cpus-per-task=1 has been specified. If using OpenMP, ensure that
salloc: 'export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}'
salloc: appears in your batch script
salloc: Pending job allocation 6595603
salloc: job 6595603 queued and waiting for resources
salloc: job 6595603 has been allocated resources
salloc: Granted job allocation 6595603
salloc: Waiting for resource configuration
salloc: Nodes clr0733 are ready for job
```

The OpenMP message was informational rather than an error.

The allocation was initially queued while waiting for available resources.

The allocation was subsequently granted.

### Allocation Summary

| Parameter | Value |
|---|---|
| Job ID | 6595603 |
| Account | isaac-utk0505 |
| Partition | campus |
| QOS | campus |
| CPU | 1 |
| Memory | 4 GB |
| Time limit | 30 minutes |
| Compute node | clr0733 |

## 6.4 Entering the Allocated Compute Node

After the allocation was granted, I launched an interactive Bash shell using `srun`.

**Command:**

```bash
srun --jobid=6595603 --pty bash
```

### Explanation

- `srun` launches a task using SLURM.
- `--jobid=6595603` uses the existing allocation.
- `--pty bash` opens an interactive Bash shell.

**Actual terminal prompt:**

```text
(base) [jsomani@clr0733 raw_data]$
```

The hostname changed from `login1` to `clr0733`, confirming that the shell was running on the assigned compute node.

---

# 7. FASTQ File Integrity Testing

## 7.1 Running the gzip Integrity Test

Once inside the compute node, I tested the integrity of the downloaded FASTQ file.

**Command:**

```bash
gzip -t SRR32581918.fastq.gz && echo "FASTQ integrity check PASSED"
```

### Explanation

The command:

```bash
gzip -t SRR32581918.fastq.gz
```

tests the gzip-compressed file without extracting it.

The second part:

```bash
echo "FASTQ integrity check PASSED"
```

prints a confirmation message.

The `&&` operator ensures that the confirmation message is printed only if the gzip test succeeds.

## 7.2 Actual Output

```text
FASTQ integrity check PASSED
```

## 7.3 Interpretation

The gzip integrity test completed successfully.

This indicated that the compressed FASTQ file could be decompressed without detected gzip errors.

Together with the matching file size, the result provided confidence that the downloaded PacBio HiFi sequencing data were intact.

The sequencing file was therefore ready for genome assembly.

---

# 8. Preparing for Genome Assembly Using Hifiasm

## 8.1 Overview of Hifiasm

The next stage is de novo genome assembly using Hifiasm.

Hifiasm is a genome assembler designed for high-accuracy long-read sequencing data, particularly PacBio HiFi reads.

The software constructs an assembly graph using overlaps between sequencing reads and generates assembled genomic sequences.

The PacBio HiFi FASTQ file will serve as the input for the assembly.

**Input:**

```text
raw_data/SRR32581918.fastq.gz
```

**Planned output directory:**

```text
assembly/
```

## 8.2 Checking Hifiasm Module Availability

Before beginning assembly, I checked whether Hifiasm was available through ISAAC's module system.

**Command:**

```bash
module avail hifiasm
```

**Result:**

No matching module was displayed.

## 8.3 Checking Whether Hifiasm Was Installed

I then checked whether the Hifiasm executable was accessible in the current environment.

**Command:**

```bash
which hifiasm
```

**Actual output:**

```text
/usr/bin/which: no hifiasm in (...)
```

### Interpretation

Hifiasm was not available in the current environment.

Therefore, Hifiasm needs to be installed or made available through another suitable software environment before genome assembly can begin.

The existing interactive allocation was intended only for preliminary checks, not for running the complete genome assembly.

---

# 9. Current Progress and Results

| Step | Result | Status |
|---|---|---|
| Organism selection | *Liriomyza sativae* | Completed |
| Sequencing dataset identification | SRR32581918 | Completed |
| Project directory setup | `test3/` | Completed |
| Analysis directory organization | Eight subdirectories | Completed |
| Dataset metadata | `hifi_metadata.tsv` | Recorded |
| PacBio HiFi FASTQ download | 8.25 GB | Completed |
| File size verification | 8,251,873,055 bytes | Completed |
| SLURM allocation | Job 6595603 | Completed |
| Compute node access | clr0733 | Completed |
| FASTQ gzip integrity test | PASSED | Completed |
| Hifiasm availability check | Not available in current environment | Completed |
| Hifiasm installation | Not yet performed | Pending |
| Genome assembly | Not yet performed | Pending |
| Assembly statistics | Not yet calculated | Pending |
| Genome completeness | Not yet assessed | Pending |
| Structural annotation | Not yet performed | Pending |
| Protein extraction | Not yet performed | Pending |
| Annotation statistics | Not yet calculated | Pending |

---

# 10. Next Steps

The next stage is to make Hifiasm available and perform de novo genome assembly using the downloaded PacBio HiFi reads.

The remaining workflow will include:

1. Hifiasm genome assembly.
2. Extraction of assembled genomic sequences.
3. Calculation of assembly statistics using BBMap.
4. Genome completeness assessment using Compleasm.
5. Structural gene prediction using Helixer.
6. Extraction of predicted protein sequences using GFFRead.
7. Annotation statistics using AGAT.
8. Comparison with the published genome assembly.

The commands, software versions, computational resources, and results will be documented after each analysis is completed.

---

# 11. References

1. [EPP622 Test 3 Instructions](https://github.com/mestato/EPP622_2026/wiki/Test-3)

2. [EPP622 Genome Annotation Workflow](https://github.com/mestato/EPP622_2026/wiki/Genome-Annotation)

3. [ENA Sequencing Dataset SRR32581918](https://www.ebi.ac.uk/ena/browser/view/SRR32581918)

4. [NCBI BioProject PRJNA1232231](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1232231)

5. [Published Genome Assembly GCA_051363215.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_051363215.1/)

6. [Hifiasm GitHub Repository](https://github.com/chhylp123/hifiasm)

7. [Compleasm GitHub Repository](https://github.com/huangnengCSU/compleasm)

8. [Helixer GitHub Repository](https://github.com/weberlab-hhu/Helixer)

9. [GFFRead GitHub Repository](https://github.com/gpertea/gffread)

10. [AGAT GitHub Repository](https://github.com/NBISweden/AGAT)
