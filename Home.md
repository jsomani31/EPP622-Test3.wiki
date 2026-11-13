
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


## 9. Installing Genome Assembly Software

### 9.1 Checking Conda Availability

After confirming that Hifiasm was not available in the current environment, I decided to install the required genome assembly tools using Conda.

Conda allows software packages and their dependencies to be installed in separate environments, making computational analyses more reproducible.

**Command:**

```bash
conda --version
```

**Actual output:**

```text
conda 26.7.1
```

This confirmed that Conda was available on the ISAAC cluster.

### 9.2 Checking Existing Conda Environments

Before creating a new environment, I checked the environments already installed.

**Command:**

```bash
conda env list
```

**Actual output:**

```text
# * -> active
# + -> frozen

base                 *   /lustre/isaac24/scratch/jsomani/miniconda3
qc                       /lustre/isaac24/scratch/jsomani/miniconda3/envs/qc
snpeff                   /lustre/isaac24/scratch/jsomani/miniconda3/envs/snpeff
snps                     /lustre/isaac24/scratch/jsomani/miniconda3/envs/snps
svs                      /lustre/isaac24/scratch/jsomani/miniconda3/envs/svs
```

There was no existing environment specifically configured for genome assembly.

Therefore, I created a separate environment named `assembly`.

### 9.3 Creating the Assembly Environment

Following the EPP622 Genome Assembly workflow, I installed the required assembly software using Bioconda and Conda-Forge.

**Command:**

```bash
conda create -n assembly \
-c conda-forge \
-c bioconda \
--strict-channel-priority \
fastp fastplong hifiasm oatk samtools gfatools bbmap -y
```

**Explanation of the command:**

| Option | Purpose |
|---|---|
| `conda create` | Creates a new software environment |
| `-n assembly` | Names the environment `assembly` |
| `-c conda-forge` | Specifies the Conda-Forge channel |
| `-c bioconda` | Specifies the Bioconda channel |
| `--strict-channel-priority` | Enforces channel priority during dependency resolution |
| `-y` | Automatically confirms the installation |

**Software installed:**

| Software | Purpose |
|---|---|
| fastp | Sequencing read preprocessing |
| fastplong | Long-read preprocessing and quality control |
| Hifiasm | De novo genome assembly |
| OATK | Assembly-related toolkit |
| SAMtools | Sequence alignment file manipulation |
| gfatools | Assembly graph processing |
| BBMap | Genome assembly statistics and sequence analysis |

**Actual installation output:**

```text
Downloading and Extracting Packages:

Preparing transaction: done
Verifying transaction: done
Executing transaction: done
```

Conda also displayed informational notices about Open MPI and Python package support.

These notices did not prevent successful installation.

**Result:** The `assembly` Conda environment was successfully created.

### 9.4 Activating the Assembly Environment

After installation, I activated the new environment.

**Command:**

```bash
conda activate assembly
```

**Terminal prompt:**

```text
(assembly) [jsomani@login1 raw_data]$
```

The `(assembly)` prefix confirmed that the new environment was active.

### 9.5 Verifying Hifiasm Installation

I checked whether Hifiasm was installed correctly.

**Command:**

```bash
hifiasm --version
```

**Actual output:**

```text
0.25.0-r726
```

Hifiasm was successfully installed.

### 9.6 Verifying fastplong Installation

I also checked the installed fastplong version.

**Command:**

```bash
fastplong --version
```

**Actual output:**

```text
fastplong 0.7.1
```

This confirmed that fastplong was available for PacBio HiFi read preprocessing.

### 9.7 Inspecting fastplong Parameters

Before running preprocessing, I inspected the available command-line options.

**Command:**

```bash
fastplong --help
```

The output confirmed that fastplong supported the following options:

| Parameter | Function |
|---|---|
| `--in` | Specifies the input sequencing file |
| `--out` | Specifies the output sequencing file |
| `--disable_quality_filtering` | Disables quality filtering |
| `--thread` | Specifies the number of threads |
| `--json` | Generates a JSON quality-control report |
| `--html` | Generates an HTML quality-control report |
| `--start_adapter` | Specifies a 5′ adapter sequence |
| `--end_adapter` | Specifies a 3′ adapter sequence |

The available parameters were used to prepare a reproducible SLURM batch script.

---

## 10. PacBio HiFi Read Preprocessing Using fastplong

### 10.1 Purpose of Read Preprocessing

Before genome assembly, sequencing reads may require preprocessing to identify or remove technical sequences such as adapters.

Although PacBio HiFi reads are highly accurate, preprocessing can help identify potential sequencing artifacts.

For this project, I used fastplong version 0.7.1.

Following the EPP622 Genome Assembly workflow, I included the `--disable_quality_filtering` option for the HiFi reads.

This disables fastplong's default quality filtering while retaining its default adapter-processing behavior.

The input dataset was:

```text
SRR32581918.fastq.gz
```

The compressed input file was approximately 8.25 GB.

### 10.2 Checking the Scripts Directory

I first verified that the directory for storing computational scripts existed.

**Command:**

```bash
ls -ld /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts
```

The directory was present.

### 10.3 Creating the fastplong SLURM Script

I created a SLURM batch script using the Nano text editor.

**Command:**

```bash
nano /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

The script was designed to execute fastplong on an ISAAC compute node rather than on the login node.

### 10.4 Complete fastplong SLURM Script

**Filename:** `01_fastplong.sh`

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

# Activate the assembly Conda environment
source /lustre/isaac24/scratch/jsomani/miniconda3/etc/profile.d/conda.sh
conda activate assembly

# Set project directory
PROJECT=/lustre/isaac24/proj/UTK0505/jsomani/test3

# Create output directory
mkdir -p "$PROJECT/assembly/fastplong"

# Preprocess PacBio HiFi reads using fastplong
fastplong \
  --in "$PROJECT/raw_data/SRR32581918.fastq.gz" \
  --out "$PROJECT/assembly/fastplong/SRR32581918.trimmed.fastq.gz" \
  --disable_quality_filtering \
  --thread 8 \
  --json "$PROJECT/assembly/fastplong/fastplong.json" \
  --html "$PROJECT/assembly/fastplong/fastplong.html"

echo "fastplong preprocessing completed successfully."
```

### 10.5 Explanation of SLURM Parameters

| Parameter | Value | Purpose |
|---|---|---|
| Job name | fastplong_Ls | Identifies the preprocessing job |
| Account | isaac-utk0505 | Specifies the ISAAC project allocation |
| Partition | campus | Selects the compute partition |
| QOS | campus | Specifies the quality-of-service setting |
| Nodes | 1 | Requests one compute node |
| Tasks | 1 | Runs one task |
| CPUs | 8 | Requests eight CPU cores |
| Memory | 32 GB | Requests memory for preprocessing |
| Time | 4 hours | Maximum allowed runtime |

These resource requests were adapted for my dataset and the ISAAC environment.

### 10.6 Explanation of fastplong Parameters

The main preprocessing command was:

```bash
fastplong \
  --in "$PROJECT/raw_data/SRR32581918.fastq.gz" \
  --out "$PROJECT/assembly/fastplong/SRR32581918.trimmed.fastq.gz" \
  --disable_quality_filtering \
  --thread 8 \
  --json "$PROJECT/assembly/fastplong/fastplong.json" \
  --html "$PROJECT/assembly/fastplong/fastplong.html"
```

**Parameter explanation:**

- `--in`: Specifies the raw PacBio HiFi FASTQ file.
- `--out`: Specifies the processed FASTQ output.
- `--disable_quality_filtering`: Prevents default quality-based read filtering.
- `--thread 8`: Uses eight processing threads.
- `--json`: Produces a machine-readable QC report.
- `--html`: Produces a visual QC report.

The original FASTQ file remains unchanged.

### 10.7 Saving the Script

After entering the script in Nano, I saved it using:

```text
Ctrl + O
Enter
Ctrl + X
```

I then verified the script contents.

**Command:**

```bash
cat /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

The script contained the intended input file, output file, resource requests, and preprocessing parameters.

---

## 11. Troubleshooting the SLURM Batch Script

### 11.1 Initial Submission Error

I initially attempted to submit the fastplong script using:

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

However, SLURM returned the following error:

```text
sbatch: error: This does not look like a batch script.
sbatch: error: The first line must start with #! followed by the path to an interpreter.
sbatch: error: For instance: #!/bin/sh
```

This indicated that SLURM could not recognize the script's interpreter directive.

### 11.2 Identifying the Problem

To inspect the first lines of the script, including invisible characters, I used:

```bash
head -n 3 /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh | cat -A
```

**Actual output:**

```text
$
#!/bin/bash$
#SBATCH --job-name=fastplong_Ls$
```

The first `$` indicated an empty line before the `#!/bin/bash` directive.

SLURM requires the interpreter directive to appear at the very beginning of the script.

### 11.3 Correcting the Script

I removed the blank first line using `sed`.

**Command:**

```bash
sed -i '1{/^$/d;}' /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

This command removes the first line only if it is empty.

### 11.4 Verifying the Correction

I checked the first three lines again.

**Command:**

```bash
head -n 3 /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh | cat -A
```

**Actual output:**

```text
#!/bin/bash$
#SBATCH --job-name=fastplong_Ls$
#SBATCH --account=isaac-utk0505$
```

The interpreter directive was now correctly positioned on the first line.

**Result:** The SLURM script formatting error was resolved.

---

## 12. Submitting the fastplong Job to ISAAC

### 12.1 Submitting the Corrected Script

After correcting the script, I submitted it again.

**Command:**

```bash
sbatch /lustre/isaac24/proj/UTK0505/jsomani/test3/scripts/01_fastplong.sh
```

**Actual output:**

```text
sbatch: --cpus-per-task=8 has been specified. If using OpenMP, ensure that
sbatch: 'export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}'
sbatch: appears in your batch script

Submitted batch job 6595809
```

The OpenMP message was advisory and did not prevent job submission.

**SLURM Job ID:** `6595809`

### 12.2 Checking the Job Status

I checked whether the submitted job had started.

**Command:**

```bash
squeue -j 6595809
```

**Initial output:**

```text
JOBID    PARTITION  NAME       USER     ST  TIME   NODES  NODELIST(REASON)
6595809  campus     fastplon   jsomani  PD  0:00   1      (Priority)
```

The job initially had the status `PD`, indicating that it was pending.

The reason `(Priority)` indicated that the job was waiting for scheduling priority and available resources.

### 12.3 Checking the Estimated Start Time

I checked whether SLURM could estimate when the job would begin.

**Command:**

```bash
squeue --start -j 6595809
```

The estimated start time was initially reported as `N/A`.

This indicated that a reliable start-time estimate was not available at that moment.

### 12.4 Inspecting Detailed Job Information

I used `scontrol` to inspect the job's detailed status.

**Command:**

```bash
scontrol show job 6595809
```

**Selected actual output:**

```text
JobId=6595809 JobName=fastplong_Ls
Account=isaac-utk0505 QOS=campus
JobState=RUNNING Reason=None
RunTime=00:00:22
TimeLimit=04:00:00
StartTime=2026-11-13T13:56:35
NodeList=ber0726
BatchHost=ber0726
ReqTRES=cpu=8,mem=32G,node=1,billing=8
```

The job had successfully transitioned from `PENDING` to `RUNNING`.

### 12.5 Job Resource Summary

| Parameter | Value |
|---|---|
| Job ID | 6595809 |
| Job name | fastplong_Ls |
| Account | isaac-utk0505 |
| Partition | campus |
| Compute node | ber0726 |
| Requested CPUs | 8 |
| Requested memory | 32 GB |
| Time limit | 4 hours |
| Start time | November 13, 2026, 13:56:35 |
| Status at last check | Running |

### 12.6 Monitoring the Job

I monitored the running job using:

```bash
squeue -j 6595809
```

**Actual output at a later check:**

```text
JOBID    PARTITION  NAME       USER     ST  TIME   NODES  NODELIST(REASON)
6595809  campus     fastplon   jsomani  R   2:43   1      ber0726
```

The `R` status confirmed that the job was running on compute node `ber0726`.

---

## 13. Inspecting fastplong Logs

### 13.1 Checking the Standard Error Log

To monitor preprocessing messages, I inspected the standard error log.

**Command:**

```bash
tail -n 20 /lustre/isaac24/proj/UTK0505/jsomani/test3/logs/fastplong_6595809.err
```

**Actual output:**

```text
Trying to detect adapter sequence at read start
Found possible adapter sequence, but it's too short: TACATACATA, specify -s TACATACATA to force trimming using this adapter
Trying to detect adapter sequence at read end
Found possible adapter sequence, but it's too short: TATGTATGTAT, specify -e TATGTATGTAT to force trimming using this adapter
```

### 13.2 Interpretation of Adapter Detection Messages

Fastplong attempted to identify adapter sequences at both the 5′ and 3′ ends of the PacBio HiFi reads.

Two candidate sequences were reported:

| Position | Candidate sequence |
|---|---|
| 5′ read start | TACATACATA |
| 3′ read end | TATGTATGTAT |

However, fastplong considered both sequences too short for automatic adapter trimming.

These messages were not sufficient to establish that the detected sequences represented genuine sequencing adapters.

Therefore, I did not manually specify adapter sequences using the `-s` or `-e` parameters.

The final QC reports will be examined before deciding whether additional preprocessing is necessary.

### 13.3 Checking the Standard Output Log

I also inspected the standard output file.

**Command:**

```bash
tail -n 20 /lustre/isaac24/proj/UTK0505/jsomani/test3/logs/fastplong_6595809.out
```

At the time of inspection, the standard output file was empty.

This did not necessarily indicate a problem because the job was still running.

### 13.4 Checking Job Completion

The following command will be used to check the final job status:

```bash
sacct -j 6595809 --format=JobID,JobName,State,Elapsed,ExitCode
```

A successful run should show `COMPLETED` with exit code `0:0`.

**Status at the time of writing:** The job had been confirmed running, but successful completion had not yet been verified.

---

## 14. Expected fastplong Output Files

The preprocessing script was configured to generate the following files:

```text
test3/
└── assembly/
    └── fastplong/
        ├── SRR32581918.trimmed.fastq.gz
        ├── fastplong.json
        └── fastplong.html
```

The output files will be inspected after the job finishes.

### Planned QC Evaluation

I will examine:

1. Number of reads before and after preprocessing.
2. Total number of bases before and after preprocessing.
3. Read length distribution.
4. Quality score distribution.
5. Adapter-trimming results.
6. Percentage of reads retained.

These statistics will help determine whether the processed HiFi reads are suitable for genome assembly.

No final preprocessing statistics have been reported yet.

---

## 15. Planned Genome Assembly Using Hifiasm

**Status: Not yet performed.**

After verifying the fastplong output, I will perform de novo genome assembly using Hifiasm.

The installed Hifiasm version is:

```text
0.25.0-r726
```

Hifiasm is designed to assemble highly accurate long sequencing reads and generate assembly graphs.

The assembly will be run on an ISAAC compute node using a separate SLURM batch script.

After assembly, the graph output will be processed using gfatools or another suitable conversion method to obtain assembled genomic sequences in FASTA format.

---

## 16. Planned Genome Assembly Evaluation

**Status: Not yet performed.**

Following assembly, I will evaluate the resulting genome using assembly statistics and completeness analysis.

### 16.1 Assembly Statistics

BBMap tools will be used to calculate:

- Total assembly length.
- Number of contigs.
- Contig N50.
- Largest contig.
- GC content.

### 16.2 Completeness Assessment

Compleasm will be used to evaluate the presence of expected conserved genes.

An appropriate insect lineage dataset will be selected.

The completeness results will help assess whether the assembled genome is sufficiently complete for structural gene annotation.

---

## 17. Planned Structural Genome Annotation

**Status: Not yet performed.**

The next stage will follow the EPP622 Genome Annotation tutorial.

### 17.1 Helixer

Helixer will be used to predict protein-coding gene structures from the assembled genome.

An appropriate insect model will be selected for the analysis.

### 17.2 GFFRead

GFFRead will be used to extract predicted protein-coding sequences and protein sequences from the annotation.

### 17.3 Compleasm

Compleasm will be used to evaluate completeness of the predicted protein set.

### 17.4 AGAT

AGAT will be used to summarize annotation features such as:

- Number of predicted genes.
- Number of transcripts.
- Number of coding sequences.
- Exon and intron statistics.

The annotation results will be compared with available information from the published *Liriomyza sativae* genome where appropriate.

---

## 18. Troubleshooting Summary

| Problem | Cause or observation | Solution |
|---|---|---|
| SLURM account error | Initial account identifier was incorrect | Used `isaac-utk0505` |
| Hifiasm unavailable | Not present in the active environment | Installed using Conda |
| SLURM script rejected | Blank line before `#!/bin/bash` | Removed first blank line using `sed` |
| Job pending | Scheduling priority | Waited for available resources |
| Adapter detection warning | Candidate adapters were too short | Deferred manual trimming pending QC review |
| Empty standard output log | No output written during initial checks | Monitored SLURM status and error log |

---

## 19. Current Progress and Results

| Analysis step | Result | Status |
|---|---|---|
| Organism selection | *Liriomyza sativae* | Completed |
| Dataset identification | SRR32581918 | Completed |
| Project setup | `test3/` | Completed |
| FASTQ download | 8.25 GB | Completed |
| FASTQ integrity | PASSED | Completed |
| Conda environment | `assembly` | Completed |
| Hifiasm installation | v0.25.0-r726 | Completed |
| fastplong installation | v0.7.1 | Completed |
| SLURM script preparation | `01_fastplong.sh` | Completed |
| SLURM troubleshooting | Resolved | Completed |
| fastplong submission | Job 6595809 | Completed |
| fastplong processing | Running at last check | In progress |
| Preprocessing QC | Not yet evaluated | Pending |
| Hifiasm assembly | Not yet performed | Pending |
| Assembly statistics | Not yet calculated | Pending |
| Compleasm assessment | Not yet performed | Pending |
| Helixer annotation | Not yet performed | Pending |
| Protein extraction | Not yet performed | Pending |
| AGAT statistics | Not yet calculated | Pending |

---

## 20. Discussion and Reflection

At this stage of the project, I have successfully selected an agriculturally important insect species, downloaded publicly available PacBio HiFi sequencing data, and prepared the computational environment required for genome assembly.

One important aspect of this assignment has been learning how to organize and execute a reproducible bioinformatics workflow on an HPC cluster.

I encountered several technical challenges, including identifying the correct SLURM account, installing software that was not available through the module system, correcting the formatting of a SLURM batch script, and interpreting job scheduling information.

These challenges helped me understand the importance of checking software availability, verifying input files, monitoring computational jobs, and carefully examining program logs.

An interesting observation during fastplong preprocessing was the identification of short candidate adapter sequences at both ends of the reads. Rather than forcing adapter trimming immediately, I decided to wait for the final QC reports before interpreting these sequences.

The next stages of the project will focus on assembling the genome, evaluating assembly quality and completeness, and predicting gene structures.

Overall, this project is helping me develop practical experience in genome assembly, annotation, and computational troubleshooting, which are important skills for insect genomics and bioinformatics research.

---

## 21. References

1. EPP622 2026 Genome Assembly Tutorial  
   https://github.com/mestato/EPP622_2026/wiki/Genome-Assembly

2. EPP622 2026 Genome Annotation Tutorial  
   https://github.com/mestato/EPP622_2026/wiki/Genome-Annotation

3. EPP622 2026 Test 3 Instructions  
   https://github.com/mestato/EPP622_2026/wiki/Test-3

4. NCBI Sequence Read Archive: SRR32581918  
   https://www.ncbi.nlm.nih.gov/sra/SRR32581918

5. NCBI BioProject: PRJNA1232231  
   https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1232231

6. Hifiasm  
   https://github.com/chhylp123/hifiasm

7. fastplong  
   https://github.com/OpenGene/fastplong

8. Compleasm  
   https://github.com/huangnengCSU/compleasm

9. Helixer  
   https://github.com/weberlab-hhu/Helixer

10. GFFRead  
    https://github.com/gpertea/gffread

11. AGAT  
    https://github.com/NBISweden/AGAT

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
