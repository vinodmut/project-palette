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

## Interactive sessions & reaching compute nodes

Verified behaviors (tested on this cluster):

- **Interactive GPU shell** — request the GPU in a single job; the allocation
  *is* your shell. Use `-Is` from a real terminal (needs a TTY):
  ```bash
  bsub -q interactive -Is -gpu "num=1:mode=exclusive_process" -W 8:00 /bin/bash
  ```
  `-q interactive` is required for `-Is` (the `normal` queue rejects it);
  conversely the `interactive` queue rejects plain batch jobs.
- **Direct SSH to a compute node is BLOCKED**, even while you have a job running
  there: the node's sshd only offers `publickey,gssapi-keyex,gssapi-with-mic`
  and no node-to-node key/ticket is set up. SSH is also denied in the *reverse*
  direction (compute → login), so a reverse-tunnel-to-the-system-sshd trick
  can't even be established. The "grab a node then `ssh` into it" HPC habit does
  not apply here.
- **To observe a running batch job**, use LSF tools from the login node — no
  SSH needed: `bpeek <id>` (live stdout/stderr), `bpeek -f <id>` (follow),
  `bjobs -l <id>` (host + resource detail).

## Containers without root (Docker / Podman / udocker / KServe)

No root, not in the `docker` group, and `/etc/subuid`+`/etc/subgid` are **empty**
for the user. Tested results on compute nodes:

| Runtime | Result | Why |
|---|---|---|
| **Docker** | ❌ denied | daemon not usable by non-root; user not in `docker` group |
| **Podman** | ⚠️ partial | binary works, but **cannot run containers** — see chain below |
| **udocker** | ✅ **works, incl. GPU** | PRoot/Fakechroot — no daemon, no subuid, no userns mapping |

### Podman — the verified failure chain
`podman version`/`info`/`unshare` work *after* overriding its paths, but `pull`/
`run` fail. Layers, in order hit:

1. No `$XDG_RUNTIME_DIR` (`/run/user/<uid>` missing — batch jobs get no logind
   session). Workaround: `export XDG_RUNTIME_DIR=/tmp/$(id -u)-pod/run`.
2. RunRoot/GraphRoot hardcoded under root-owned `/run/user/<uid>`. Workaround:
   `podman --root /tmp/$(id -u)-pod/graph --runroot /tmp/$(id -u)-pod/run ...`.
3. No systemd user session. Workaround: `--cgroup-manager=cgroupfs` (warnings
   only).
4. **HARD BLOCK (admin-only): empty `/etc/subuid`/`/etc/subgid`.** Podman gets a
   single UID (`container 0 → host <uid>`, size 1); any image needing a second
   UID (e.g. `nobody`=65534 for `/home`) fails at unpack with
   `lchown ...: invalid argument` / `insufficient UIDs ... in user namespace`.
   Almost every real image needs >1 UID, so this blocks container execution
   universally.

**KServe is not achievable unprivileged here.** It needs a real Kubernetes
(Kind/k3d = "k8s nodes are containers"), which needs a working rootless
container runtime (Podman — blocked at layer 4) plus cgroup delegation and
privileged GPU passthrough for pods. udocker runs single containers via PRoot
and cannot host a kubelet, so it can't run k8s either.

**Admin ask to unblock Podman** (and a shot at Kind/KServe):
> Please add subordinate UID/GID ranges for `<user>` — e.g.
> `<user>:1000000:65536` in both `/etc/subuid` and `/etc/subgid` on the compute
> nodes — to enable rootless Podman.

### udocker — the working path (verified GPU)
Installs to home (shared across nodes), no admin needed:
```bash
pip3 install --user udocker          # one-time
export PATH=$HOME/.local/bin:$PATH
udocker install                      # fetches PRoot engines into ~/.udocker
```
Run a GPU container inside a job:
```bash
udocker pull nvidia/cuda:12.4.1-base-ubuntu22.04
udocker create --name=cuda nvidia/cuda:12.4.1-base-ubuntu22.04
udocker setup --nvidia cuda          # GPU passthrough
udocker run cuda nvidia-smi          # A100 visible inside the container (verified)
```
For serving, the same flow with `vllm/vllm-openai` gives the OpenAI-compatible
endpoint KServe would have exposed — minus the k8s control plane, which buys
nothing on a single ephemeral LSF allocation.

> Note: udocker's banner prints to stdout *after* the command output, so a
> `| tail` can make real output look missing — capture full output to verify.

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
