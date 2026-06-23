# CCC Cluster — GPU jobs (IBM Spectrum LSF)

Notes for running GPU workloads (e.g. serving the Palette LoRA locally instead
of RITS) on the CCC cluster reached via `ssh ccc-login-node`.

## What the cluster is

- **Scheduler:** IBM Spectrum LSF 10.1 — commands `bsub`, `bjobs`, `bhosts`,
  `bqueues`, `lsload`. (Not Slurm; there is no `jbsub` wrapper.)
- **Login node:** `ccc-login2` (RHEL 9). Don't run compute here — submit jobs.
- **GPUs:** NVIDIA A100 SXM4, **40 GB** each, **8 per host**
  (`cccxc501`, `cccxc502`, `cccxc503`, `cccxc505`, `cccxc508`, …).
- **Queues:** `normal` (batch) and `interactive` are `Open:Active`. Others
  (`priority`, `short`, `night`, `idle`, `owners`) are typically `Open:Inact`.
- **Modules:** environment modules are available (`module avail`, `module load`).

A single 40 GB A100 comfortably holds a 32B model at Q4 (~19–20 GB) or a 20B
model in fp16 — so the Palette adapter (on either base) fits on one GPU.

## 1. Telling GPU state / availability

```bash
ssh ccc-login-node

# GPU inventory + used/reserved memory and job counts, per GPU, per host
bhosts -gpu

# Live per-GPU telemetry: utilization, memory used, temp, mode, health
lsload -gpuload

# Host-level CPU-slot availability
bhosts

# Queue status
bqueues
```

**Reading it — what counts as free:**

- In `bhosts -gpu`, a GPU with `MUSED ≈ 1G`, `NJOBS 0`, `RSV 0` is **idle**
  (the ~1G is just driver overhead).
- In `lsload -gpuload`, `gpu_ut 0%` + `gpu_mused 1G` + `gpu_status ok` confirms
  it's free and healthy. `gpu_mode 3` is the default/exclusive mode.

One-liner for fully-idle GPUs:

```bash
bhosts -gpu | awk '$5=="1G" && $6=="0G" {print}'
```

## 2. Interactive GPU session

LSF interactive jobs use `bsub -Is` (interactive + pseudo-terminal); GPUs are
requested with `-gpu`.

```bash
# 1 GPU, interactive bash, on the interactive queue
bsub -q interactive -Is -gpu "num=1:mode=exclusive_process" /bin/bash
```

Once you land on the compute node:

```bash
nvidia-smi                 # confirm assigned GPU(s)
echo $CUDA_VISIBLE_DEVICES # LSF sets this to your allocation
```

Useful variants:

```bash
# 2 GPUs + 32 GB RAM + 4 cores, 8-hour wall clock
bsub -q interactive -Is \
     -gpu "num=2:mode=exclusive_process" \
     -n 4 -R "rusage[mem=32G]" -W 8:00 /bin/bash

# Pin to a specific node you saw is idle (e.g. cccxc503)
bsub -q interactive -Is -m cccxc503 -gpu "num=1" /bin/bash
```

## 3. Managing jobs

```bash
bjobs            # your running / pending jobs
bjobs -l <id>    # full detail, incl. assigned host + GPU
bkill <id>       # cancel a job
```

## 4. Batch (non-interactive) submission

```bash
bsub -q normal -gpu "num=1:mode=exclusive_process" \
     -n 4 -R "rusage[mem=32G]" -W 4:00 \
     -o run.%J.out -e run.%J.err \
     ./my_gpu_script.sh
```

`%J` expands to the job ID in the output/error filenames.

## Relevance to Palette

The goal is to serve the fine-tuned designer/coder model on a cluster GPU and
point the harness at it instead of RITS:

1. Grab an interactive A100 (section 2).
2. `module avail cuda` / `module load` the CUDA + Python toolchain.
3. Serve the model (e.g. vLLM or llama.cpp) with the palette LoRA adapter on
   its matching base (gpt-oss:20b adapter → gpt-oss base; Qwen adapter →
   Qwen2.5-Coder-32B base) — both fit one 40 GB A100.
4. Point `llm.py` / `config.py` at the node's OpenAI-compatible endpoint.

> The adapter weights are **not** in this repo, and neither is the training
> code — only the inference harness. The trained LoRA must come from wherever
> it was produced.
