# Optimisation
---

## Safe cmds
Command	Impact on running jobs
sinfo, squeue	                Reads Slurm status. Safe.
scontrol show nodes	Reads node information. Safe.
lscpu, numactl --hardware	    Reads CPU/NUMA configuration. Safe.
free -h	Reads                   memory usage. Safe.
df -h, lsblk	                Reads storage information. Safe.
ls, cat, sed	                Reads files. Safe, provided you're inspecting rather than editing.
command -v      	            Checks whether programs are installed. Safe. 

## Checks

- jobs in queue
```bash
squeue
```

- inspect the nodes
```bash
sinfo -N -l
```

- detailed information, including CPU allocation, memory and node state
```bash
scontrol show nodes
```


- CPU, memory and storage
``` bash
echo "===== CPU INFORMATION ====="
lscpu

echo "===== CPU CORE MAPPING ====="
lscpu -e=CPU,CORE,SOCKET,NODE,ONLINE

echo "===== NUMA INFORMATION ====="
numactl --hardware

echo "===== MEMORY ====="
free -h

echo "===== STORAGE ====="
df -h "$HOME"

echo "===== DISK INFORMATION ====="
lsblk
```

##

##
6. What this means for our optimisation strategy
We have identified three promising areas to investigate:
Area	Why investigate it?	Priority
Compiler optimisation	Current GNU build used -O2; CPU supports AVX-512	High
MPI decomposition	Current 6 × 8 decomposition hasn't been proven optimal	High
CPU placement	We need to verify compute-node topology and rank binding	Medium

---
# Documentation

---

## Compiler variants

The repository provides two SPECFEM3D variants:

- Standard package: GNU Fortran (`gfortran`).
- Tuned package: Intel compiler configuration (`specfem3d-intel`).

The Orkney benchmark wrapper defaults to the Intel variant.
A separate GNU Orkney variant is also available.

Important:
The package selected by a Nix build command is not necessarily
the same package selected by the benchmark wrapper.

Before comparing performance, record the exact executable,
compiler, MPI, HDF5 and compiler flags used for each run.

---

# SPECFEM3D — Build and Performance Investigation

## 1. Existing benchmark toolchain

Both saved runs were built using the standard GNU package.

| Component | Configuration |
|---|---|
| Application | SPECFEM3D Cartesian v4.1.1 |
| Compiler | GNU Fortran |
| Fortran runtime | libgfortran 16.2.0 |
| MPI | OpenMPI 5.0.11 |
| HDF5 | Parallel HDF5 1.14.6 |
| Build system | Nix |

## 2. Intel candidate configuration

The repository also defines a separate Intel build:

| Component | Configuration |
|---|---|
| Compiler | Intel ifx |
| MPI | Intel MPI |
| HDF5 | Intel-built HDF5 |
| Optimisation | -O2 |
| Floating point | -fp-model=precise |
| CPU target | -march=graniterapids |

This is a candidate for a controlled comparison against GNU.

## 3. Judge demonstration commands

### Hardware
- lscpu
- free -h
- sinfo -N -l

### Software
- nix --version
- srun --version
- ldd <path-to-xspecfem3D>

### Results
- cat timing.json
- cat result.json
- cat commands.txt
- sha256sum <benchmark-executables>

## 4. Experiment principles

- Preserve official benchmark inputs and physics.
- Record compiler flags and software dependencies.
- Keep a separate result directory for every experiment.
- Verify correctness before comparing performance.
- Compare equivalent workloads and resource allocations.
- Record timings for individual stages as well as total runtime.