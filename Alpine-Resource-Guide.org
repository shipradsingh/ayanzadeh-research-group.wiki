* CU Boulder Computing Resources Guide

** Overview
This guide explains how to run your code on remote high-performance computing (HPC) resources—specifically multi-core GPU clusters like Alpine, Summit, and Blanca at CU Boulder. It is designed for beginners and includes information on allocations, service units, SLURM, and file transfer.

** Clusters
A cluster is a type of supercomputer made up of many smaller computers (called nodes) that work together.

| Cluster | Best For? | Hardware | Free to Use? | Limitations |
|--------|-----------|----------|---------------|-------------|
| Alpine | GPU-accelerated workloads (deep learning, quantum simulation, decoding) | NVIDIA A100/V100 GPUs, CPU-only and high-memory partitions | Yes, with allocation | Partitions vary (aa100, amilan); /scratch is temporary; no large-scale storage in /home |
| Summit | High-memory, data-heavy jobs | CPU-only nodes, up to 1.5 TB RAM | Yes, with RC account | No GPUs, not GPU-optimized, retired in 2023 |
| Blanca | Custom CPU jobs, teaching, flexible setups | Mostly CPU nodes, some GPUs | Some partitions free, others cost-share | Limited GPU availability, not ideal for heavy GPU jobs |

** Service Units (SUs)
1 SU = 1 hour of computation on 1 CPU core or 1 physical GPU.

- 1 GPU for 1 hour = 1 SU
- 2 GPUs for 3 hours = 6 SUs
- 8 CPU cores for 2 hours = 16 SUs

Each project is assigned a number of SUs per year to spend like compute credits.

** Allocations
An allocation gives you a certain number of SUs for using Alpine or other clusters.

https://www.colorado.edu/rc/userservices/allocations

*** Allocation Types (Alpine)

| Tier | Use-Case | Typical SU Range | When to Use |
|------|----------|------------------|-------------|
| Trailhead Auto-Allocation | Small jobs, testing, benchmarking | A few thousand/month | Automatically granted when you register |
| Ascent Allocation | Medium research computing | Up to 350,000/year | Ideal for most research group projects |
| Peak Allocation | Large-scale, long-term projects | 350,000 to 6,000,000+/year | Requires proposal and review |

** Getting Started (Alpine)
1. Create an account on CURC.
2. Request Ascent or Peak allocation.

*** How to Request an Ascent Allocation
1. Fill out the Ascent Allocation Request Form.
2. Wait for confirmation email.

*** How to Request a Peak Allocation
1. Download and complete the Peak Supplementary Document.
2. Fill out the Peak Request Form.

*** How to Renew Allocation
1. You'll get a reminder email.
2. Submit renewal form.
3. Wait for confirmation.

** Logging into Your RC Account

*** SSH Instructions

**** macOS/Linux
#+BEGIN_SRC sh
ssh your-identikey@login.rc.colorado.edu
#+END_SRC

**** Windows (e.g., PuTTY)
Hostname: `login.rc.colorado.edu`

** What is SLURM?
SLURM = Simple Linux Utility for Resource Management.

- `sinteractive` – for interactive sessions
- `sbatch` – for batch scripts

** Syncing Code to Alpine

*** Option 1: scp
#+BEGIN_SRC sh
scp -r /path/to/local/folder your-identikey@login.rc.colorado.edu:/home/your-identikey/your-remote-folder-path
#+END_SRC

*** Option 2: rsync
#+BEGIN_SRC sh
rsync -avz /path/to/local/folder/ your-identikey@login.rc.colorado.edu:/home/your-identikey/your-remote-folder-path/
#+END_SRC

*** Option 3: GitHub
Git is installed on the cluster.

** Example Folder Layout
#+BEGIN_EXAMPLE
my_project/
├── main.py
├── requirements.txt
├── utils.py
└── config.yaml
#+END_EXAMPLE

** Project Files

*** main.py
#+BEGIN_SRC python
import torch
print("Running on CUDA:", torch.cuda.is_available())
#+END_SRC

*** requirements.txt
#+BEGIN_SRC sh
numpy
scipy
torch
matplotlib
#+END_SRC

** Running Your Code

*** Option 1: Interactive Jobs
#+BEGIN_SRC sh
module load slurm/alpine
sinteractive --account=ucb633_asc1 --time=01:00:00 --qos=normal --partition=amilan --nodes=1 --gpus=1
cd /home/your-identikey/your-remote-folder-path/my_project
pip install --user -r requirements.txt
python main.py
#+END_SRC

*** Option 2: Batch Jobs

**** run_job.sh
#+BEGIN_SRC sh
#!/bin/bash
#SBATCH --account=ucb633_asc1
#SBATCH --time=01:00:00
#SBATCH --qos=normal
#SBATCH --partition=amilan
#SBATCH --nodes=1
#SBATCH --ntasks=24
#SBATCH --job-name=fiddle_test
#SBATCH --error=fiddle_test_%j.err
#SBATCH --output=fiddle_test_%j.out
#SBATCH --mail-type=ALL
#SBATCH --mail-user=shipra.singh@colorado.edu

cd /home/shsi2591/work/neural_networks/fiddle
python3 -m venv env
source env/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python3 src/download_fma.py
python3 src/process_fma.py
python3 src/train.py
python3 src/test.py
#+END_SRC

Submit with:
#+BEGIN_SRC sh
sbatch run_job.sh
#+END_SRC

** Job Management

- View queue: `squeue --user=<IDENTIKEY> --start`
- Cancel job: `scancel <JOB_ID>`

** Containerization
Use Apptainer instead of Docker:
https://curc.readthedocs.io/en/latest/software/containerization.html

** Using Anaconda

*** environment.yml
#+BEGIN_SRC sh
name: <ENV_NAME>
dependencies:
  - python>=<PYTHON_VERSION>
  - anaconda
  - pip
  - pip:
      - -r requirements.txt
#+END_SRC

** Running Cirq with GPUs (qsim)
Follow:
https://quantumai.google/qsim/overview

#+BEGIN_SRC sh
export image_name=nvcr.io/nvidia/cuquantum-appliance:25.03-x86_64
apptainer pull ${image_name}.sif docker://${image_name}
apptainer run --gpus all --rm ${image_name} python <PATH_TO_PYTHON_SCRIPT>
#+END_SRC

** Monitoring Usage
Visit: https://portals.rc.colorado.edu/projects/list

** Final Tips
- Use `sinteractive` for testing
- Use `sbatch` for production
- Clean /scratch
- Include `--account=ucb633_asc1` in all jobs

** Publishing Acknowledgment
"This work utilized the Alpine high performance computing resource at the University of Colorado Boulder..."