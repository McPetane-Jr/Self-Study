I'm Running my benchmark rn which is ECSim, my teammate wants to start getting familiar with SPECFEM3D while we wait, he's gonna take take over the chat from here
For SPECFEM3D, we can work through the following while ECSim runs:

Understand SPECFEM3D — what it simulates, how it works and what the benchmark measures.

Inspect the competition requirements — required datasets, configurations and submission files.

Check the build — executable binaries, MPI dependencies and Nix packages.

Understand the execution workflow — mesh generation, database generation and simulation.

Prepare Slurm scripts — node allocation, MPI ranks and CPU binding.

Performance tuning — identify suitable configurations for the cluster.

Validate results — ensure the simulation produces valid competition outputs.

The cluster currently has three nodes (head, compute1, compute2), with 16 physical cores per node and the Slurm partition main. We should avoid interfering with the running ECSim benchmark while preparing SPECFEM3D.

For your teammate: Have you already built SPECFEM3D, or are we starting from scratch? Also, send through the competition instructions for SPECFEM3D so we can work towards the exact requirements rather than a generic installation.

Hey there teammate here 

So, we're basically starting from scratch and for context I'm using wsl on my machine.

Here's the Readme for the SCPFEM3D benchmark


[scc@head:~]$ exit
logout
Connection to 100.72.53.58 closed.
pride@DESKTOP-211UNDE:/mnt/c/Users/Mcpet$ cd ~
pride@DESKTOP-211UNDE:~$ ls
collab-agent-scc26  scc-nationals26  snap  uwc-cluster-template  uwc-hpc-skills
pride@DESKTOP-211UNDE:~$ cd scc-nationals26/
pride@DESKTOP-211UNDE:~/scc-nationals26$ ls
 CHPC_2026_SCC_National_Meeting_Timetable.pdf   ECsim  'ExaHyPe 2'   HPL_HPCG   IO500   Llamacpp   MATHWORKS   README.md   SPECFEM3D_Cartesian   WRF
pride@DESKTOP-211UNDE:~/scc-nationals26$ cat SPECFEM3D_Cartesian/README.md
SPECFEM3D_Cartesian
===================

SPECFEM3D_Cartesian is an open-source spectral-element seismic wave propagation solver developed by the Computational Infrastructure for Geodynamics (CIG) and Princeton University. It uses the continuous Galerkin spectral-element method (SEM) to simulate 3D acoustic, elastic, anelastic, and poroelastic seismic wave propagation at local and regional scales.
More recent documentation and source code updates can be found in the official [SPECFEM3D repository](https://github.com/SPECFEM/specfem3d).

# Installation Instructions

The solver is written primarily in Fortran 2003/2008 with C utilities, and its distributed-memory parallelisation is implemented via MPI. Additionally, parallel I/O for large wavefield movies, shakemaps, and seismograms relies on parallel HDF5.

## Obtaining the source code

A copy of the `v4.1.1` release source code can be obtained from GitHub:
```bash
cd <PATH-TO-BUILD>
git clone --depth 1 --branch v4.1.1 --recurse-submodules --shallow-submodules \
  https://github.com/SPECFEM/specfem3d.git

```

## Dependencies

Install or build your choice of `Fortran` (`gfortran` / `ifx`) and `C` (`gcc` / `icx`) compilers, an `MPI` implementation (`OpenMPI` / `MPICH` / `Intel MPI`), and `HDF5` compiled with parallel MPI-I/O support (`--enable-parallel`).

> [!TIP]
> Ensure that your HDF5 library was compiled using the exact same MPI compiler wrappers (`mpicc` / `mpif90`) that you intend to use for SPECFEM3D, and that `MPI_INC`, `HDF5_INC`, and `HDF5_LIBS` are exported or available in your environment.

## Building SPECFEM3D_Cartesian

Descend into the `specfem3d` folder from the GitHub repository you cloned earlier:

```bash
cd <PATH-TO-BUILD>/specfem3d

```

Configure the build with MPI and parallel HDF5 enabled, targeting your compute node CPU architecture, and compile the three core pipeline binaries (`xmeshfem3D`, `xgenerate_databases`, and `xspecfem3D`):

```bash
./configure FC=${FC:-gfortran} CC=${CC:-gcc} MPIFC=${MPIFC:-mpif90} \
  --with-mpi \
  MPI_INC=<MPI_INCLUDE_DIR> \
  --with-hdf5 \
  HDF5_INC=<HDF5_INCLUDE_DIR> \
  HDF5_LIBS="-L<HDF5_LIB_DIR> -Wl,-rpath,<HDF5_LIB_DIR>" \
  FCFLAGS="-O3 -march=<CPU_ARCH>"

make -j$(nproc) xmeshfem3D && \
make -j$(nproc) xgenerate_databases && \
make -j$(nproc) xspecfem3D

```

> [!TIP]
> Should your CPU architecture support it, set `<CPU_ARCH>` to `native` (when compiling directly on the compute nodes) or your specific microarchitecture (e.g., `cascadelake`, `znver4`, `sapphirerapids`) to enable AVX2 / AVX-512 vectorization.

Should your application successfully compile, link, and build, you will have the `xmeshfem3D`, `xgenerate_databases`, and `xspecfem3D` binary executables inside the `bin/` directory.

# Benchmark: 2014 Orkney Earthquake

Navigate to your provided `orkney/` benchmark workspace:

```bash
cd <PATH-TO-ORKNEY-BENCHMARK>

```

The provided bundle contains:

```text
orkney/
  DATA/                     Par_file, CMTSOLUTION, STATIONS
  DATA/meshfem3D_files/     Mesh_Par_file, interfaces.dat, flat1-5.dat
  orkney_map_clean.png      Base map for the visualisation

```

> [!NOTE]
> Map credit: Basemap: © Esri, TomTom, Garmin, USGS, © OpenStreetMap contributors. Map extent (EPSG:32735, UTM 35S, metres): `W 429731`, `E 528929`, `S 6982352`, `N 7082200`.

> [!NOTE]
> **Source of the earthquake solution:** the moment tensor, location and depth in `DATA/CMTSOLUTION` come from the Global CMT (GCMT) catalogue entry for the 5 August 2014 Orkney event. A GCMT solution describes the *centroid* of the rupture, not the located hypocentre, so the source position and depth will not exactly match other catalogues or the town of Orkney itself. This is expected. Do **not** edit `CMTSOLUTION`; the benchmark is scored against this exact source.
>
> You can look up the original catalogue entry yourself here: [Global CMT search result for 5 August 2014](https://www.globalcmt.org/cgi-bin/globalcmt-cgi-bin/CMT5/form?itype=ymd&yr=2014&mo=8&day=5&otype=ymd&oyr=2014&omo=8&oday=5&jyr=1976&jday=1&ojyr=1976&ojday=1&nday=1&lmw=0&umw=10&lms=0&ums=10&lmb=0&umb=10&llat=-30&ulat=-24&llon=24&ulon=30&lhd=0&uhd=1000&lts=-9999&uts=9999&lpe1=0&upe1=90&lpe2=0&upe2=90&list=4)

## Examining the input configuration files

Before running, make a clean backup copy of the baseline `DATA/` folder so you can restore it cleanly for Stage 3:

```bash
cp -r DATA DATA_baseline

```

Inspect the primary simulation and mesh parameter files:

```bash
# Your choice of text editor: nano / vim
vim DATA/Par_file
vim DATA/meshfem3D_files/Mesh_Par_file

```

> [!CAUTION]
> Do not modify the physics inputs (`CMTSOLUTION`, `STATIONS`, `interfaces.dat`, or `flat1-5.dat`), nor any simulation parameters other than MPI decomposition (`NPROC`, `NPROC_XI`, `NPROC_ETA`) during the baseline run!

These files control the main simulation components:

### Simulation and mesh parameters

* **MPI Domain Decomposition:** `NPROC_XI` and `NPROC_ETA` in `DATA/meshfem3D_files/Mesh_Par_file`, and `NPROC` in `DATA/Par_file` (must satisfy `NPROC_XI * NPROC_ETA = NPROC`).
* **Grid Resolution:** `NEX_XI` and `NEX_ETA` in `DATA/meshfem3D_files/Mesh_Par_file` (and corresponding element ranges under `NREGIONS`).
* **Time Stepping:** Time step size `DT` and total number of time steps `NSTEP` in `DATA/Par_file` (**NB: These and the mesh resolution are the parameters you will scale up in Stage 3 after completing your visualisation**).
* **Source & Receivers:** Earthquake moment tensor and centroid location (from the GCMT catalogue) in `DATA/CMTSOLUTION`, and seismic recording stations in `DATA/STATIONS`.

### Simulation outputs

When `MOVIE_SURFACE = .true.` and `CREATE_SHAKEMAP = .true.` are enabled in `DATA/Par_file`, the solver writes parallel HDF5 datasets and XDMF metadata descriptors into `OUTPUT_FILES/`:

* `seismograms.h5`: Synthetic three-component velocity/displacement waveforms at each station.
* `movie_surface.h5` & `movie_surface.xmf`: Time-evolving surface wavefield snapshots for 2D/3D visualisation.
* `shakemap.h5` & `shakemap.xmf`: Peak ground motion distribution across the domain surface.
* `output_mesher.txt`, `output_generate_databases.txt`, `output_solver.txt`: Execution logs and stability diagnostics.

## Running the Baseline Benchmark

Create the required output and MPI database directories, link or copy your compiled `bin/` executables into the run directory, and execute the three-stage workflow using `mpirun` (matching `-np <N>` to your configured `NPROC`):

```bash
mkdir -p OUTPUT_FILES DATABASES_MPI
time ( mpirun -np <N> ./bin/xmeshfem3D && \
       mpirun -np <N> ./bin/xgenerate_databases && \
       mpirun -np <N> ./bin/xspecfem3D )

```

You are required to complete all `7700` time steps of the baseline simulation unmodified (aside from `NPROC` settings) and retain `seismograms.h5` and `output_*.txt` from `OUTPUT_FILES/` for submission.

# Benchmark Visualisation

You will now visually inspect the propagation of the seismic surface wave across the Orkney region using [ParaView](https://www.paraview.org/).

> [!IMPORTANT]
> Decide whether you will run ParaView locally on your laptop (after transferring `OUTPUT_FILES/movie_surface.*` and `orkney_map_clean.png`) or directly on a compute/login node over SSH X11 forwarding or Client-Server mode.

## Install ParaView

Follow the instructions [here](https://gitlab.kitware.com/paraview/paraview) to build from source (or install a precompiled binary release for your workstation), paying close attention to dependencies:

```bash
git clone --recursive https://gitlab.kitware.com/paraview/paraview.git
mkdir paraview_build
cd paraview_build
cmake -GNinja -DPARAVIEW_USE_PYTHON=ON -DPARAVIEW_USE_MPI=ON -DVTK_SMP_IMPLEMENTATION_TYPE=TBB -DCMAKE_BUILD_TYPE=Release ../paraview
ninja

```

### Configure SSH X11 Forwarding (if running remotely)

* Install `xorg-server` and `xorg-xauth`.
* Ensure your SSH server is configured for `X11Forwarding`.

Start ParaView by executing its binary:

```bash
bin/paraview

```

## Visualising Results

Generate an animation of the surface wave propagating over the georeferenced Orkney base map. Remember to click `Apply` after configuring each step in ParaView:

1. **Load the surface wavefield:** Ensure `movie_surface.xmf` and `movie_surface.h5` are in the same directory, then open the XDMF metadata file using the **XDMF Reader** (not `Xdmf3Reader`):
`File` → `Open` → `movie_surface.xmf` → select **XDMF Reader** → `Apply`
2. **Configure flat map colouring:** Because the model surface is flat, display wave amplitude as colour across the plane rather than warping terrain elevation. Select the wavefield component in the colouring drop-down menu and adjust the colour map / opacity so the underlying map remains visible.
3. **Georeference and place the base map:** Import `orkney_map_clean.png` and map/transform its bounds to match the EPSG:32735 (UTM 35S, metres) coordinates of the simulation domain (`W 429731`, `E 528929`, `S 6982352`, `N 7082200`).
4. **Plot the stations and epicentre:** Extract the station coordinates from `DATA/STATIONS` and the epicentre coordinates from `DATA/CMTSOLUTION` (the GCMT centroid location, converted to UTM 35S), and mark them on the map:

    | Name | X (UTM 35S Easting) | Y (UTM 35S Northing) |
    | --- | --- | --- |
    | ORKN | `<x>` | `<y>` |
    | KLER | `<x>` | `<y>` |
    | STIL | `<x>` | `<y>` |
    | POTC | `<x>` | `<y>` |
    | VILJ | `<x>` | `<y>` |
    | EPICENTRE (GCMT centroid) | `<x>` | `<y>` |

5. **Record 
SPECFEM3D is worth a total of 10% of your competition score, split across three stages. Since you're using WSL, we can prepare and familiarise ourselves with the software locally before using the cluster.

1. Understand what we're running
SPECFEM3D simulates seismic wave propagation through a three-dimensional model of the Earth. In this benchmark, you're recreating the 2014 Orkney earthquake.

The software consists of three executables that must run sequentially.

DATA/

Earthquake source, seismic stations, mesh and simulation parameters
1. xmeshfem3D

Generates the computational mesh and divides the domain between MPI processes.

2. xgenerate_databases

Generates the numerical databases and calculates material properties and stability constraints.

3. xspecfem3D

Performs the actual earthquake simulation.

OUTPUT_FILES/

Seismograms, wavefield snapshots, shakemaps and execution logs
Unlike HPL, where you essentially execute one binary, SPECFEM3D requires an entire computational pipeline.

2. Competition objectives
Stage 1 — Baseline

2%

Complete all 7700 time steps.
Stage 2 — Visualisation

4%

Create and present a ParaView animation.
Stage 3 — Heavy run

4%

Complete 6000 steps on a refined mesh and minimise runtime.
The visualisation alone accounts for 40% of the available SPECFEM3D marks, so don't leave that until the last minute.

'Virtual earthquakes' used to forecast Los Angeles quake risk
EFISPEC3D : prédiction numérique des sismogrammes pour le risque sismique | BRGM
SDSC Researchers Win NVIDIA’s 2015 Global Impact Award
These are examples of the type of visualisation you'll eventually be producing.

3. What we can do while ECSim runs
Since you're using WSL, I suggest dividing the work as follows:

Your laptop (WSL/Windows)

Cluster

Understand configuration files

Production Nix build

Compile a practice build

Baseline simulation

Learn the execution pipeline

MPI performance tuning

Prepare submission documentation

Heavy simulation

Install and learn ParaView

Generate output datasets

We can do this without consuming the cluster's computational resources while your teammate runs ECSim.

4. First, inspect what we already have
Run the following commands on your WSL terminal.

Check your operating system:

cat /etc/os-release

Check your available hardware:

nproc
free -h
lscpu

Check the provided benchmark files:

cd ~/scc-nationals26/SPECFEM3D_Cartesian
ls -lah
find . -maxdepth 3 -type f

Check whether you already have the dependencies:

command -v gcc
command -v gfortran
command -v mpirun
command -v mpif90
command -v h5pfc
command -v nix

5. Proposed MPI configurations
Your cluster has three nodes with 16 physical cores each, giving us up to 48 physical cores.

The baseline mesh has horizontal dimensions of 144 × 96 elements. This gives us several candidate MPI decompositions.

MPI ranks

NPROC_XI

NPROC_ETA

Nodes at 16 ranks/node

4

2

2

1 (partial)

8

4

2

1 (partial)

16

4

4

1

32

8

4

2

48

8

6

3

These are candidate configurations based on horizontal mesh divisibility, not yet validated against all SPECFEM3D meshing constraints.

We will eventually test which configuration performs best rather than assuming that 48 ranks will automatically be the fastest.

6. Baseline versus heavy run
Parameter

Baseline

Heavy

Time steps

7700

6000

Time step size

0.0055 s

0.00275 s

X elements

144

288

Y elements

96

192

Surface movie

Enabled

Disabled

Shakemap

Enabled

Disabled

The heavy run has four times as many horizontal mesh elements. Despite having fewer time steps, it will be substantially more computationally demanding.

For now, run the commands in Section 4 and send me the output. We'll establish your WSL environment, inspect the benchmark files and determine whether SPECFEM3D has already been packaged in the team's Nix repository before building anything unnecessarily.

How long do you think running the benchmark will take?
On your three-node cluster (48 physical cores), I would provisionally budget 3–6 hours for the entire SPECFEM3D benchmark, including visualisation and preparation.

Task

Rough planning estimate

Compilation and dependency setup

10–30 minutes

Baseline mesh and database generation

2–10 minutes

Baseline simulation (7700 steps)

20–60 minutes

ParaView visualisation

30–60 minutes

Heavy mesh and database generation

5–20 minutes

Heavy simulation (6000 steps)

60–180 minutes

Total

2–6 hours approximately

These are unvalidated planning estimates, not measured runtimes for your hardware. Actual execution could fall outside these ranges.

Why is the heavy run expensive?
The horizontal mesh resolution doubles in both directions:

288
×
192
144
×
96
=
4
144×96
288×192
​
 =4
Accounting for the reduced number of time steps:

4
×
6000
7700
≈
3.12
4× 
7700
6000
​
 ≈3.12
The heavy run therefore has approximately 3.12 times the element-time-step workload of the baseline. However, disabling surface movie and shakemap generation reduces I/O overhead.

How to get a more accurate estimate
Once the baseline solver starts, we can extrapolate from its progress.

Time taken for 100 steps

Estimated baseline runtime

10 seconds

13 minutes

30 seconds

39 minutes

60 seconds

1 hour 17 minutes

120 seconds

2 hours 34 minutes

I would prioritise getting the baseline running as soon as possible. The visualisation and baseline together account for 60% of the available SPECFEM3D marks.

While ECSim runs, you can prepare the build, install ParaView on Windows and familiarise yourself with the visualisation workflow.


1 selection
Does the readme include this as part of what we submit?
Yes. The README explicitly requires the following output datasets from both the baseline and heavy runs:

Output file

Baseline

Heavy

seismograms.h5

Required

Required

output_mesher.txt

Required

Required

output_generate_databases.txt

Required

Required

output_solver.txt

Required

Required

movie_surface.h5

For visualisation

Disabled

movie_surface.xmf

For visualisation

Disabled

shakemap.h5

Not explicitly required for submission

Disabled

shakemap.xmf

Not explicitly required for submission

Disabled

You must also submit:

README.md documenting your build and execution configurations.

Build and compilation scripts.

All three compiled executables.

The .mp4 ParaView animation.

You do not need to generate the output datasets manually. SPECFEM3D generates them during execution. Your responsibility is to preserve the required files from both runs separately, particularly before clearing OUTPUT_FILES/ for the heavy run.


1 selection
After or before sshing into the cluster?
Before SSHing into the cluster. Run those commands directly on your local WSL terminal:

pride@DESKTOP-211UNDE:~$

Not on the cluster:

[scc@head:~]$

The purpose is to establish what dependencies and resources you have on your laptop.

We'll use your local machine to practise and prepare SPECFEM3D without interfering with the ongoing ECSim benchmark.

When we're ready to build the production version and submit Slurm jobs, we'll SSH into the cluster. I'll explicitly indicate whether each subsequent command should be run on WSL or the cluster.


1 selection
Yes, main priority rn is getting the benchmarks done so we have something to submit before today 2pm, optimization comes later after the submissions

On the hpl and  hpcg  benchmarks we had to do them in intel and gnu? Are we gonna do the same for this one? And why/ why not
No, SPECFEM3D does not require both Intel and GNU builds. Based on the competition README, you only need one working implementation.

The README explicitly gives you a choice of compilers and MPI implementations.

Component

GNU build

Intel build

Fortran compiler

gfortran

ifx

C compiler

gcc

icx

MPI

OpenMPI

Intel MPI

HDF5

Parallel HDF5 built with OpenMPI

Parallel HDF5 built with Intel MPI

Unlike your HPL and HPCG requirements, the SPECFEM3D README does not specify separate submissions for different compiler toolchains.

Which should we use?
I recommend GNU + OpenMPI + parallel HDF5 initially, unless your team's Nix repository already has a working Intel build.

GNU is the default compiler choice in the provided installation instructions, and we want to minimise dependency and compatibility issues before the deadline.

Priority before 14:00
Given the deadline, I would change our approach:

Build SPECFEM3D directly for the cluster rather than spending time compiling a practice version on WSL.

Complete the baseline simulation using the maximum available suitable MPI ranks.

Preserve the baseline submission files.

Complete the ParaView visualisation.

Complete the heavy simulation.

Package and submit everything.

We can experiment with Intel compilers, CPU binding, alternative MPI decompositions and compiler flags after securing valid results.

A slower, valid submission is worth considerably more than an optimised but incomplete benchmark.

The only uncertainty is whether the organisers have issued additional requirements outside the README you provided. Based strictly on that README, one build is sufficient.


1 selection
pride@DESKTOP-211UNDE:~/scc-nationals26$ cat /etc/os-release
PRETTY_NAME="Ubuntu 26.04 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04 (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo
pride@DESKTOP-211UNDE:~/scc-nationals26$ nproc
8
pride@DESKTOP-211UNDE:~/scc-nationals26$ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       615Mi       6.9Gi       3.9Mi       332Mi       7.0Gi
Swap:          2.0Gi          0B       2.0Gi
pride@DESKTOP-211UNDE:~/scc-nationals26$ cd ~/scc-nationals26/SPECFEM3D_Cartesian
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ ls -lah
total 32K
drwxr-xr-x  4 pride pride 4.0K Dec  7 16:48 .
drwxr-xr-x 12 pride pride 4.0K Dec  7 16:48 ..
-rw-r--r--  1 pride pride  13K Dec  7 16:48 README.md
drwxr-xr-x  2 pride pride 4.0K Dec  7 16:48 images
drwxr-xr-x  3 pride pride 4.0K Dec  7 16:48 orkney
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ find . -maxdepth 3 type f
find: paths must precede expression: `type'
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ find . -maxdepth 3 -type f
./images/movie_surf_3.jpg
./README.md
./orkney/DATA/CMTSOLUTION
./orkney/DATA/STATIONS
./orkney/DATA/Par_file
./orkney/orkney_map_clean.png
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ command -v gcc
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ command -v gfortran
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ command -v mpirun
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ command -v mpif90
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ command -v h5pfc
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$ command -v nix
/nix/var/nix/profiles/default/bin/nix
pride@DESKTOP-211UNDE:~/scc-nationals26/SPECFEM3D_Cartesian$
Your WSL environment is sufficient for preparation, but given the 14:00 deadline, we should move directly to preparing the cluster build.

1. Environment assessment
Component

Status

Operating system

Ubuntu 26.04 LTS

Logical CPUs

8

RAM

7.6 GiB

Nix

Installed

GCC

Not in PATH

GFortran

Not in PATH

MPI

Not in PATH

Parallel HDF5

Not in PATH

Orkney benchmark

Present

Do not install the missing dependencies using apt yet. Your team uses Nix to manage benchmark builds, and we want to maintain compatibility with the cluster.

2. Verify the benchmark files
Run locally on WSL:

cd ~/scc-nationals26/SPECFEM3D_Cartesian
find orkney -type f

Your previous find command had a depth limit, so it did not display the mesh configuration files.

Also run:

grep -E '^(NPROC|NSTEP|DT|MOVIE_SURFACE|CREATE_SHAKEMAP|LOCAL_PATH)[[:space:]]*=' orkney/DATA/Par_file

grep -E '^(NPROC_XI|NPROC_ETA|NEX_XI|NEX_ETA)[[:space:]]*=' orkney/DATA/meshfem3D_files/Mesh_Par_file

3. Check whether SPECFEM3D is already packaged
SSH into the cluster:

ssh scc@100.72.53.58

Then run:

cd ~/uwc-packages
ls

Search the repository for any existing SPECFEM3D package:

git grep -in specfem

Check for existing executables:

find ~/gcroots ~/uwc-nix-work -iname '*specfem*' 2>/dev/null

Check which nodes are currently occupied:

squeue
sinfo -N -l

All these commands are inspection-only and should not interfere with ECSim.

4. Our execution plan
Verify benchmark input files.
Locate or build the GNU SPECFEM3D package.
Prepare the baseline workspace and Slurm script.
Run the baseline on available resources.
Preserve baseline results.
Run the heavy benchmark.
Complete ParaView visualisation on Windows, in parallel with the heavy run.
Prepare the final submission.
I've deliberately moved the visualisation alongside the heavy run to save time, provided the organisers permit that ordering.

Send me the outputs from Sections 2 and 3. If your teammate has already packaged SPECFEM3D, we could save considerable time by reusing that build.

Here's the output

Good news: your team has already packaged SPECFEM3D and developed an automated benchmark runner. We do not need to build everything from scratch.

1. What we found
Component

Status

SPECFEM3D v4.1.1

Packaged

GNU/OpenMPI build

Present in ~/gcroots/

Intel build

Packaged, availability not yet confirmed

Automated baseline runner

Available

Automated heavy runner

Available

Automated output validation

Available

Automated MP4 generation

Available

Automated submission packaging

Available

Full-length simulations

Still outstanding

Your team previously completed a 200-step test using 48 MPI ranks, including mesh generation, database generation, simulation and MP4 rendering.

The Intel version was approximately 10% faster in that practice test.

2. Available cluster resources
head

Idle

16 physical cores · Approximately 61 GiB RAM
compute1

Running ECSim

16 physical cores · Approximately 61 GiB RAM
compute2

Idle

16 physical cores · Approximately 61 GiB RAM
Illustrative allocation based on the earlier one-rank ECSim run; actual CPU allocation needs confirmation.
We could potentially start SPECFEM3D on head and compute2 using 32 MPI ranks without disturbing ECSim.

3. Important: organiser approval
Your team's SPECFEM3D package includes a one-line upstream HDF5 bug fix.

Without this fix, the mesher crashes when creating an HDF5 integer attribute. According to your team's documentation, the fix does not change the numerical algorithm or simulation inputs.

However, the documentation indicates that organiser approval is still outstanding. Ask your teammate whether this has since been approved.

4. Next commands
Run everything below on the cluster, where you currently are.

First, read your team's exact execution instructions:

cd ~/uwc-packages
sed -n '1,125p' tests/specfem3d/README.md

Check the existing GNU build:

ls -lah ~/gcroots/specfem-orkney-gnu/bin/

~/gcroots/specfem-orkney-gnu/bin/specfem-orkney --help

~/gcroots/specfem-orkney-gnu/bin/specfem-orkney run --help

Check whether the Intel runner is already built:

ls -d /nix/store/*-specfem-orkney* 2>/dev/null

Check ECSim's actual resource allocation:

scontrol show job 121

5. Our immediate priorities
Get the existing benchmark runner working.

Launch the full 7700-step baseline.

Generate and preserve the visualisation.

Launch the full 6000-step heavy run.

Validate and package the submission.

Your team's documentation already provides automation for nearly all of this.

Do not start another compilation yet. Send me the outputs from Section 4, and we'll establish the exact Slurm execution commands using what is already installed.

Also, your repository lists the official submission deadline as 17:50, but we'll continue treating 14:00 as your target deadline to leave a safety margin.

Does the githb contain everything we need to run this benchmarks or do we need to wait for the hosts to give us something to work with, cause ik with ECSim, kieren couldn't run case 3 because he doesn't have it
Based on the official SPECFEM3D README, you do not need to wait for the organisers to release another dataset.

Unlike ECSim Case 3, SPECFEM3D appears to have all its required simulation inputs provided in the orkney/ directory.

The heavy benchmark also uses the same dataset as the baseline. You simply modify the specified mesh resolution and time-stepping parameters.

Confirmed from your terminal output
Required input

Available?

Par_file

Yes

CMTSOLUTION

Yes

STATIONS

Yes

Mesh_Par_file

Yes

interfaces.dat

Yes

All five flat*.dat files

Yes

orkney_map_clean.png

Yes

SPECFEM3D source and build recipe

Yes

Benchmark execution scripts

Yes

Your team's repository even contains copies of the organiser's inputs with Git blob IDs for integrity verification. 
Pasted text(20261208-010709).txt

The only outstanding organiser dependency
You need to confirm whether the organisers approve your team's HDF5 bug fix. This is a software compatibility issue, not a missing dataset. 
Pasted text(20261208-010709).txt

The full-length runs also remain untested.

We can begin preparing SPECFEM3D immediately. There is no documented missing dataset preventing us from completing all three stages and securing the full 10% of competition marks, subject to successful execution and organiser acceptance.


Pasted text(20261208-013308).txt
Document

1 selection
Here's the output, and I chose the 14:00 target to leave room for the unexpected, there's always problems that pop up, after running please note that we need to log all the problems we've faced so I'll need to to explain it clear so I understand it and can explain it in a way that makes shows understanding to the judges when quizzed, but that's for after running it or after a fix.

Also Kieren's done with ECSim
Since Kieren has finished ECSim and squeue is empty, we can prepare SPECFEM3D to use all three nodes with 48 MPI ranks.

Your output confirms the following:

Component

Status

GNU SPECFEM3D runner

Installed

Intel SPECFEM3D runner

Not found among realised packages checked

Benchmark inputs

Available

Baseline automation

Ready

Heavy run automation

Ready

ParaView automation

Ready

Slurm queue

Empty

HDF5 patch approval

Still needs confirmation

We'll use the existing GNU build rather than spend additional time building Intel.

Throughout the benchmark, we'll retain a record of every problem we encounter, including:

What failed and the associated error.

The technical cause.

How we diagnosed it.

What we changed and why it worked.

How we verified the solution.

How to explain it to the judges.

We'll prioritise resolving problems during execution and cover the underlying technical concepts after each fix.

1. Check cluster readiness
Run everything from this point on the cluster, not WSL.

sinfo -N -l
squeue
df -h "$HOME" /data

Check that the results management tool is available:

ls ~/gcroots
command -v scc-results

Check that all three nodes can access the installed runner and shared working directory:

srun -p main -N3 -n3 --ntasks-per-node=1 \
  bash -c 'hostname; test -x "$HOME/gcroots/specfem-orkney-gnu/bin/specfem-orkney" && echo "Runner OK"; df -h "$HOME"'

2. Prepare the environment
export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"
export OMP_NUM_THREADS=1

export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

mkdir -p "$UWC_NIX_WORK/results/specfem3d"
mkdir -p "$UWC_BEST"

Record the repository version:

cd ~/uwc-packages
git rev-parse HEAD
git status --short

3. Obtain a Slurm allocation
I recommend using tmux so that the benchmark continues even if your SSH connection drops.

tmux new -s specfem

Inside tmux, request all three nodes:

salloc \
  --partition=main \
  --nodes=3 \
  --ntasks=48 \
  --ntasks-per-node=16 \
  --cpus-per-task=1 \
  --exclusive \
  --no-requeue \
  --time=06:00:00 \
  --job-name=specfem-baseline

This reserves the entire cluster, so confirm with Kieren and the other teammates that nobody needs to launch another benchmark simultaneously.

4. Run the baseline
Before executing this section, confirm that the organisers have approved the HDF5 backport. Your team's documentation explicitly requires approval before using the patched build for scoring.

Once approved, run:

export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"
export OMP_NUM_THREADS=1
export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

BASE="$UWC_NIX_WORK/results/specfem3d/baseline-$(date +%Y%m%d-%H%M%S)"

echo "$BASE"

Then launch:

specfem-orkney run orkney-baseline \
  --ranks 48 \
  --nodes 3 \
  --run-dir "$BASE" \
  --keep-databases

This is the execution workflow specified by your team's README.

It automatically handles:

Copy the original organiser inputs.
Configure the 6 × 8 MPI decomposition.
Generate the computational mesh.
Generate MPI databases.
Execute all 7700 time steps.
Check the generated outputs.
Record the benchmark results.
5. Our target schedule
Time

Objective

03:40–04:00

Preflight and launch

04:00–05:30

Baseline execution

05:30–06:30

Visualisation and validation

06:30–11:30

Heavy benchmark

11:30–12:30

Submission assembly and documentation

12:30–14:00

Contingency buffer

These are planning targets, not measured execution times.

6. Technical issue log — Issue 001
We already have one documented technical issue from the team's preparation.

Field

Description

Issue

HDF5 integer attribute creation failure

Affected version

SPECFEM3D 4.1.1

Dependency

HDF5 1.14.6

Affected attribute

count_def_mat

Cause

Incorrect resizing of an integer datatype using the attribute name's length

Fix

Backport upstream commit 4f8b2995

Numerical algorithm changed?

No

Benchmark inputs changed?

No

Approval

Unconfirmed

We'll cover this in greater technical detail when preparing for the judges.

For now, execute Sections 1 and 2 and send me the output. I want to confirm storage capacity, node availability and executable accessibility before we commit the entire cluster to the baseline.

Give the commands so i can check again
Run the following on the cluster head node, after SSHing in.

1. Check node availability and running jobs
sinfo -N -l
squeue

2. Check available storage
df -h "$HOME" /data

3. Check installed SPECFEM3D packages
ls ~/gcroots
ls -lah ~/gcroots/specfem-orkney-gnu/bin/
ls -d /nix/store/*-specfem-orkney* 2>/dev/null

4. Check the results management tool
command -v scc-results
ls ~/gcroots/scc-results/bin/

5. Verify all three nodes can access the runner
srun -p main -N3 -n3 --ntasks-per-node=1 \
  bash -c 'hostname; test -x "$HOME/gcroots/specfem-orkney-gnu/bin/specfem-orkney" && echo "Runner OK" || echo "Runner MISSING"; df -h "$HOME"'

6. Check repository status
cd ~/uwc-packages
git rev-parse HEAD
git status --short

Send me the complete output. These commands will not launch the benchmark or modify its configuration. Step 5 briefly requests resources on all three nodes, so it may wait if another job is running.

Once everything is confirmed, we can proceed with the baseline, subject to the

I want to find if the intel thing aint there or not give me the command to check
Run this on the cluster head node:

ls -d /nix/store/*specfem*intel* /nix/store/*-specfem-orkney* 2>/dev/null

Also check the garbage collection roots:

ls -lah ~/gcroots | grep -i specfem

Look for:

specfem3d-intel — Intel solver build.

specfem-orkney-1 — default Intel benchmark runner.

specfem-orkney-gnu-1 — GNU benchmark runner.

If a path ends in .drv, it is only a build derivation, not proof that the compiled package is installed.

Send me the output.

Failed
From step 1 & 2:


[scc@head:~/uwc-packages]$ sinfo -N -l
squeue
df -h "$HOME" /data
Tue Dec 08 03:53:13 2026
NODELIST   NODES PARTITION       STATE CPUS    S:C:T MEMORY TMP_DISK WEIGHT AVAIL_FE REASON
compute1       1     main*        idle 32     1:16:2  62259        0      1   (null) none
compute2       1     main*        idle 32     1:16:2  62259        0      1   (null) none
head           1     main*        idle 32     1:16:2  62259        0      1   (null) none
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb3       438G   37G  379G   9% /
/dev/sda1       279G   37G  243G  14% /data

[scc@head:~/uwc-packages]$ ls ~/gcroots
command -v scc-results
ecsim-x  exahype2-acoustic  hpcg-mkl-prebuilt  hpcg-scc  hpl-scc  io500  llama-scc  mpi-ring  scc-results  specfem-orkney-gnu  wrf

[scc@head:~/uwc-packages]$ srun -p main -N3 -n3 --ntasks-per-node=1 \
  bash -c 'hostname; test -x "$HOME/gcroots/specfem-orkney-gnu/bin/specfem-orkney" && echo "Runner OK"; df -h "$HOME"'
head
Runner OK
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb3       438G   37G  379G   9% /
compute2
Runner OK
compute1
Runner OK
Filesystem      Size  Used Avail Use% Mounted on
10.0.0.1:/home  438G   37G  379G   9% /home
Filesystem      Size  Used Avail Use% Mounted on
10.0.0.1:/home  438G   37G  379G   9% /home

[scc@head:~/uwc-packages]$ export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"
export OMP_NUM_THREADS=1

export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

mkdir -p "$UWC_NIX_WORK/results/specfem3d"
mkdir -p "$UWC_BEST"

[scc@head:~/uwc-packages]$ cd ~/uwc-packages
git rev-parse HEAD
git status --short
ad3d8d85646885cd0acc3cb81f008fd0de3ff51e
?? HPCG-Benchmark_3.1_2026-12-07_14-10-46.txt
?? HPCG-Benchmark_3.1_2026-12-07_14-10-47.txt
?? done
?? echo
?? hpcg20261207T141046.txt
?? hpcg20261207T141047.txt
?? ssh

[scc@head:~/uwc-packages]$ tmux new -s specfem

Step 3 output before running the baseline:

I pasted the picture since i can't copy on tmux, there's an option not recognised and I wanna make sure if its harmless or means anything before proceeding

The error is harmless to the cluster, but it prevented the Slurm allocation from being created.

--no-requeue is an option for sbatch, not salloc. That was an error in my previous command. Simply remove it.

1. Corrected Slurm allocation
Run this inside tmux:

salloc \
  --partition=main \
  --nodes=3 \
  --ntasks=48 \
  --ntasks-per-node=16 \
  --cpus-per-task=1 \
  --hint=nomultithread \
  --exclusive \
  --time=06:00:00 \
  --job-name=specfem-baseline

I've also added --hint=nomultithread because your output confirms that each node has 16 physical cores and 32 logical CPUs. We want one MPI rank per physical core.

You should receive something similar to:

salloc: Granted job allocation <job_id>
salloc: Nodes compute[1-2],head are ready for job
2. Preflight results
Everything you checked looks good.

Check

Result

All three nodes idle

Passed

Physical cores

48 total

Logical CPUs

96 total

RAM

Approximately 182 GiB total

Shared home storage available

379 GiB

Runner accessible across nodes

Passed

scc-results package present

Passed

Shared NFS filesystem

Passed

Tracked repository modifications

None reported

The untracked files in your Git repository do not appear to be a problem. Leave them alone.

3. Technical issue log — Issue 002
Field

Explanation

Problem

Slurm rejected --no-requeue

Cause

Incorrect command-line option for salloc

Diagnosis

Slurm explicitly reported an unrecognised option

Fix

Remove --no-requeue

Impact on simulation

None

Resources consumed

None by the failed allocation

Status

Fix provided; awaiting verification

This is a command syntax issue, not a problem with SPECFEM3D, MPI or the cluster infrastructure.

4. Verify the allocation
Once the corrected command succeeds, run:

echo "$SLURM_JOB_ID"
echo "$SLURM_JOB_NODELIST"
echo "$SLURM_NTASKS"

Then:

srun -n48 --ntasks-per-node=16 hostname | sort | uniq -c

Expected output:

16 compute1
16 compute2
16 head
That confirms Slurm can launch 48 tasks with the intended distribution, although it does not yet verify MPI communication.

We are ready to request the allocation. The remaining external blocker for a scored run is organiser approval of the HDF5 patch.


1 selection
I can't ask for approval rn since its 4am and they haven't gotten here yet, I'll run it now, then flag it as something to bring up as soon as they get here, but I'll need us to go over what the issue is in detail once its running, so I know how to answer question if they ask any.
Then if they don't approve we'll simply take the approch they recommend and rerun rather than waiting and doing nothing rn? That sound like a valid strategy no?
Yes, that's a reasonable strategy given the time constraints, provided the competition rules permit practice runs before approval.

Rather than waste several hours waiting for the organisers, we can:

Run the full baseline using the patched GNU build as a provisional, unapproved run.

Preserve all outputs, logs, build information and patch disclosures.

Generate and inspect the visualisation.

Ask the organisers for approval as soon as they arrive.

If approved, confirm whether the existing results are eligible for scoring.

If rejected, implement their recommended solution and rerun.

Do not submit or classify the results as officially valid until they confirm acceptance.

What we'll cover once it's running
I'll explain the HDF5 issue in detail, including:

What HDF5 is and why SPECFEM3D requires it.

What parallel HDF5 does.

What the count_def_mat attribute represents.

Why the original source code fails.

What the upstream patch changes.

Why the fix does not change the numerical algorithm.

How we can demonstrate that to the judges.

What alternatives exist if the patch is rejected.

The important distinction is that we are fixing a software compatibility bug, not modifying the benchmark to gain a performance advantage.

For now, proceed with the baseline commands from Step 4, assuming your Slurm allocation succeeded and practice execution is permitted.

We'll mark the run in our issue log as provisional — organiser approval pending.

Failed
We good so far?
Yes, everything has worked correctly so far.

Check

Status

Slurm allocation

Granted — Job 126

Nodes allocated

All three

Total tasks

48

compute1

16 tasks

compute2

16 tasks

head

16 tasks

Environment variables

Configured

Baseline output path

Defined

Previous Slurm syntax issue

Resolved

However, SPECFEM3D itself is not running yet. The R in squeue indicates that your resource allocation is active, not that the simulation has started.

Launch the baseline now
In the same terminal, execute:

specfem-orkney run orkney-baseline \
  --ranks 48 \
  --nodes 3 \
  --run-dir "$BASE" \
  --keep-databases

Do not exit the terminal or cancel job 126.

Monitor progress
From a separate SSH terminal, you can monitor the simulation with:

squeue --steps -j 126

And check which output files are being generated:

ls -lh ~/uwc-nix-work/results/specfem3d/baseline-20261208-041457/

Send me the initial output after launching.

We'll treat this as a provisional run pending organiser approval of the HDF5 patch. Once we confirm the simulation is progressing, we can go through the HDF5 issue in detail so you're prepared to explain it to the judges.

pride@DESKTOP-211UNDE:/mnt/c/Users/Mcpet$ ssh scc@100.72.53.58
Last login: Tue Dec  8 03:02:36 2026 from 100.72.97.171

[scc@head:~]$ squeue --steps -j 126
         STEPID     NAME PARTITION     USER      TIME NODELIST
          126.3 xspecfem      main      scc      0:37 compute[1-2],head

[scc@head:~]$ squeue --steps -j 126
         STEPID     NAME PARTITION     USER      TIME NODELIST
          126.3 xspecfem      main      scc      0:51 compute[1-2],head

[scc@head:~]$ ls -lh ~/uwc-nix-work/results/specfem3d/baseline-20261208-041457/
total 2.7M
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:25 bin
-rw-r--r-- 1 scc scc  813 Dec  8 04:27 commands.txt
drwxr-xr-x 3 scc scc 4.0K Dec  8 04:27 DATA
drwxr-xr-x 3 scc scc 4.0K Jan  1  1970 DATA_baseline
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:27 DATABASES_MPI
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 databases.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 databases.stdout
-rw-r--r-- 1 scc scc    0 Dec  8 04:25 mesher.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 04:25 mesher.stdout
-r--r--r-- 1 scc scc 2.7M Jan  1  1970 orkney_map_clean.png
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:28 OUTPUT_FILES
-rw-r--r-- 1 scc scc  137 Dec  8 04:25 run.json
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:25 scripts
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 solver.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 solver.stdout

[scc@head:~]$
The benchmark is now running successfully so far. It has already progressed through mesh generation and database generation and reached the actual solver.

Phase 1 — Mesh generation

xmeshfem3D
Completed

Phase 2 — Database generation

xgenerate_databases
Completed

Phase 3 — Simulation

xspecfem3D · 7700 time steps
Running

Phase 4 — Output validation

Pending
Phase 5 — Visualisation

Pending
The empty .stderr files are encouraging. SPECFEM3D writes its main progress information into its own output files rather than standard output.

1. Check actual simulation progress
Run this in your second SSH terminal:

BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

ls -lh "$BASE/OUTPUT_FILES"

Then:

tail -n 60 "$BASE/OUTPUT_FILES/output_solver.txt"

To monitor it continuously:

tail -f "$BASE/OUTPUT_FILES/output_solver.txt"

Press Ctrl+C to stop monitoring. This will not stop the simulation.

Send me the solver output so we can estimate the remaining runtime.

2. Understanding the HDF5 issue for the judges
Now that the simulation is running, we can cover the technical issue.

What is HDF5?
HDF5 stands for Hierarchical Data Format version 5.

Scientific simulations produce enormous amounts of structured numerical data. Rather than storing everything in ordinary text files, HDF5 provides an efficient binary format that supports:

Multidimensional numerical arrays.

Metadata describing the stored data.

Large datasets.

Parallel reading and writing through MPI.

SPECFEM3D uses HDF5 to store simulation-related data, including the required seismic waveforms.

What exactly went wrong?
SPECFEM3D v4.1.1 contains a bug in its HDF5 attribute-writing routine, h5_add_attribute_i.

An attribute is essentially metadata attached to an HDF5 object.

The problematic attribute is:

count_def_mat
The original code incorrectly attempted to resize an integer datatype according to the length of the attribute's name.

The name count_def_mat contains 13 characters, whereas the native integer involved in this operation occupies four bytes.

Correct integer representation

1

2

3

4

4 bytes · 32-bit integer
Incorrect resized representation

13-byte datatype with only 32 bits of integer precision
HDF5 1.14.6 rejected this unusual datatype when SPECFEM3D attempted to create the attribute.

Consequently, the mesh generation process failed before the actual numerical simulation could begin.

How did our team fix it?
The SPECFEM3D developers already addressed this bug in upstream commit:

4f8b2995c71664920995b000e00b7e1ef3f6c161

Your team backported that fix to the competition's required version, v4.1.1.

A backport means taking a specific fix from a newer version of software and applying it to an older version without upgrading the entire application.

The fix removes the incorrect datatype resize and its associated error-handling lines, preserving the original native integer representation.

Does this affect the benchmark's mathematics?
The patch does not modify:

The seismic wave equations.

The numerical solver.

The mesh resolution.

The simulation time step.

The physical input parameters.

The MPI decomposition.

It corrects how an integer metadata attribute is stored.

That is why the team considers it a compatibility fix rather than a numerical optimisation.

3. How to explain it to the judges
If they ask why you modified the source code, you could say:

We encountered a compatibility issue between SPECFEM3D v4.1.1 and parallel HDF5 1.14.6. The application incorrectly resized a native integer datatype based on the length of its attribute name, causing HDF5 to reject the attribute during mesh generation.

We identified an existing upstream fix and backported it to the required version. The modification only corrects the HDF5 metadata-writing routine and does not change the numerical solver or benchmark inputs. We have retained the exact patch and documented it for transparency.

4. Updated issue log
Issue

Status

001 — HDF5 datatype incompatibility

Technically resolved; organiser approval pending

002 — Unsupported Slurm --no-requeue option

Resolved and verified

Three-node task distribution

Verified

Mesh generation

Completed

Database generation

Completed

Full baseline simulation

Running

The successful mesh generation on the physical cluster provides further evidence that the HDF5 fix works. However, it does not independently establish numerical equivalence or organiser acceptance.

For now, leave the simulation running. We need to inspect output_solver.txt next.

[scc@head:~]$ BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

ls -lh "$BASE/OUTPUT_FILES"
total 53M
-rw-r--r-- 1 scc scc  740 Dec  8 04:25 mesh_quality_histogram.txt
-rw-r--r-- 1 scc scc  50M Dec  8 04:36 movie_surface.h5
-rw-r--r-- 1 scc scc  65K Dec  8 04:36 movie_surface.xmf
-rw-r--r-- 1 scc scc  13K Dec  8 04:27 output_generate_databases.txt
-rw-r--r-- 1 scc scc   79 Dec  8 04:27 output_list_sources.txt
-rw-r--r-- 1 scc scc  565 Dec  8 04:27 output_list_stations.txt
-rw-r--r-- 1 scc scc  15K Dec  8 04:27 output_meshfem3D.txt
-rw-r--r-- 1 scc scc  72K Dec  8 04:36 output_solver.txt
-rw-r--r-- 1 scc scc  311 Dec  8 04:25 plot_mesh_quality_histogram.gnu
-rw-r--r-- 1 scc scc 264K Dec  8 04:27 plot_source_time_function.txt
-rw-r--r-- 1 scc scc 487K Dec  8 04:36 seismograms.h5
-rw-r--r-- 1 scc scc 1.3M Dec  8 04:36 shakemap.h5
-rw-r--r-- 1 scc scc 1.4K Dec  8 04:36 shakemap.xmf
-rw-r--r-- 1 scc scc  430 Dec  8 04:27 sr.vtk
-rw-r--r-- 1 scc scc   27 Dec  8 04:27 starttimeloop.txt
-rw-r--r-- 1 scc scc  207 Dec  8 04:27 surface_from_mesher.h
-rw-r--r-- 1 scc scc 1010 Dec  8 04:27 timestamp000005
-rw-r--r-- 1 scc scc  764 Dec  8 04:27 timestamp000100
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000200
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000300
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000400
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000500
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000600
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000700
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000800
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp000900
-rw-r--r-- 1 scc scc  764 Dec  8 04:28 timestamp001000
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001100
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001200
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001300
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001400
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001500
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001600
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001700
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001800
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp001900
-rw-r--r-- 1 scc scc  764 Dec  8 04:29 timestamp002000
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002100
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002200
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002300
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002400
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002500
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002600
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002700
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002800
-rw-r--r-- 1 scc scc  764 Dec  8 04:30 timestamp002900
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003000
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003100
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003200
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003300
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003400
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003500
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003600
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003700
-rw-r--r-- 1 scc scc  764 Dec  8 04:31 timestamp003800
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp003900
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004000
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004100
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004200
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004300
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004400
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004500
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004600
-rw-r--r-- 1 scc scc  764 Dec  8 04:32 timestamp004700
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp004800
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp004900
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005000
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005100
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005200
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005300
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005400
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005500
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005600
-rw-r--r-- 1 scc scc  764 Dec  8 04:33 timestamp005700
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp005800
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp005900
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006000
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006100
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006200
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006300
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006400
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006500
-rw-r--r-- 1 scc scc  764 Dec  8 04:34 timestamp006600
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp006700
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp006800
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp006900
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp007000
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp007100
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp007200
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp007300
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp007400
-rw-r--r-- 1 scc scc  764 Dec  8 04:35 timestamp007500
-rw-r--r-- 1 scc scc  764 Dec  8 04:36 timestamp007600
-rw-r--r-- 1 scc scc  686 Dec  8 04:36 timestamp007700
-rw-r--r-- 1 scc scc 1.7K Dec  8 04:27 values_from_mesher.h

[scc@head:~]$ tail -n 60 "$BASE/OUTPUT_FILES/output_solver.txt"
 Elapsed time in seconds =    485.09539086500001
 Elapsed time in hh:mm:ss =      0 h 08 m 05 s
 Mean elapsed time per time step in seconds =    6.46793842E-02
 Max norm displacement vector U in all slices (m) =    9.37297440
 Time steps done =         7500  out of         7700
 Time steps remaining =          200
 Estimated remaining time in seconds =    12.9358768
 Estimated remaining time in hh:mm:ss =      0 h 00 m 12 s
 Estimated total run time in seconds =    498.031281
 Estimated total run time in hh:mm:ss =      0 h 08 m 18 s
 We have done    97.4025955     % of that
 The run will finish approximately on (in local time): Tue Dec 08, 2026 04:35

 Time step #         7600
 Time:    39.1945000      seconds
 Elapsed time in seconds =    491.55216551199999
 Elapsed time in hh:mm:ss =      0 h 08 m 11 s
 Mean elapsed time per time step in seconds =    6.46779165E-02
 Max norm displacement vector U in all slices (m) =    9.37298107
 Time steps done =         7600  out of         7700
 Time steps remaining =          100
 Estimated remaining time in seconds =    6.46779156
 Estimated remaining time in hh:mm:ss =      0 h 00 m 06 s
 Estimated total run time in seconds =    498.019958
 Estimated total run time in hh:mm:ss =      0 h 08 m 18 s
 We have done    98.7013016     % of that
 The run will finish approximately on (in local time): Tue Dec 08, 2026 04:36

 Time step #         7700
 Time:    39.7444992      seconds
 Elapsed time in seconds =    498.02223751600002
 Elapsed time in hh:mm:ss =      0 h 08 m 18 s
 Mean elapsed time per time step in seconds =    6.46782145E-02
 Max norm displacement vector U in all slices (m) =    9.37298584
 Time steps done =         7700  out of         7700
 Time steps remaining =            0
 Estimated remaining time in seconds =    0.00000000
 Estimated remaining time in hh:mm:ss =      0 h 00 m 00 s
 Estimated total run time in seconds =    498.022247
 Estimated total run time in hh:mm:ss =      0 h 08 m 18 s
 We have done    100.000000     % of that

 Writing the seismograms
 Component: .semd
 Total number of receivers collected is            5  out of            5
 Creating seismograms in HDF5 file format
   writing waveforms by main...
   seismogram file: ./OUTPUT_FILES/seismograms.h5
 Total number of time steps written:         7700
 Writing the seismograms by main proc alone took    9.35645401E-03  seconds

 Time loop finished. Timing info:
 Total elapsed time in seconds =    498.54971361700001
 Total elapsed time in hh:mm:ss =      0 h 08 m 18 s

 finalizing simulation


 End of the simulation


[scc@head:~]$ tail -f "$BASE/OUTPUT_FILES/output_solver.txt"

 Time loop finished. Timing info:
 Total elapsed time in seconds =    498.54971361700001
 Total elapsed time in hh:mm:ss =      0 h 08 m 18 s

 finalizing simulation


 End of the simulation

^C

[scc@head:~]$
The full baseline simulation has successfully completed. It took considerably less time than we anticipated.

SPECFEM3D — Orkney baseline
100% completed
7700 / 7700 time steps
Solver runtime
8m 18s
Time per step
64.68 ms
MPI ranks
48
Receivers collected
5 / 5
1. Current benchmark status
Stage

Status

Competition weight

Mesh generation

Completed

—

Database generation

Completed

—

Baseline simulation

Completed

2%

Visualisation

Pending rendering

4%

Heavy simulation

Pending

4%

Organiser approval

Pending

—

All the expected output files are present, including:

File

Size

seismograms.h5

487 KB

movie_surface.h5

50 MB

movie_surface.xmf

65 KB

shakemap.h5

1.3 MB

shakemap.xmf

1.4 KB

2. Validate the baseline
Run these commands in your second SSH terminal:

export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"

BASE="$UWC_NIX_WORK/results/specfem3d/baseline-20261208-041457"

specfem-orkney verify "$BASE"

Inspect the recorded results:

ls -lh "$BASE"
cat "$BASE/timing.json"
cat "$BASE/run.json"

Check Slurm accounting:

sacct -j 126 --format=JobID,JobName,State,Elapsed,ExitCode

3. Generate the visualisation
Your team has already automated the ParaView rendering process.

First check the available options:

specfem-orkney-movie --help

Then execute:

specfem-orkney-movie --run "$BASE"

Once it finishes, locate the generated video:

find "$BASE" -name '*.mp4' -ls

We will need to inspect the actual video before accepting it.

4. Estimated heavy benchmark runtime
The heavy benchmark doubles the horizontal mesh resolution in both directions.

Parameter

Baseline

Heavy

NEX_XI

144

288

NEX_ETA

96

192

Time steps

7700

6000

DT

0.0055

0.00275

Surface movie

Enabled

Disabled

Shakemap

Enabled

Disabled

A simplistic horizontal workload estimate gives:

288
×
192
×
6000
144
×
96
×
7700
≈
3.12
144×96×7700
288×192×6000
​
 ≈3.12
That would suggest approximately 26 minutes of solver runtime. However, this excludes changes to the vertical mesh, memory requirements, communication overhead and database generation.

We should have substantial time before your 14:00 target if the heavy run proceeds without complications.

5. Technical issue log update
Issue

Status

001 — HDF5 datatype incompatibility

Full baseline completed with fix; approval pending

002 — Unsupported Slurm option

Resolved

Three-node MPI execution

Successfully demonstrated

Full-length baseline

Completed

HDF5 output generation

Successfully demonstrated

New technical failures

None observed

Do not delete the baseline directory or release the Slurm allocation yet. We can reuse the allocation for the heavy benchmark after completing the visualisation, provided sufficient allocation time remains.

The immediate priority is validating the baseline and generating the MP4. Official scoring eligibility remains subject to organiser approval.

[scc@head:~]$ export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"

BASE="$UWC_NIX_WORK/results/specfem3d/baseline-20261208-041457"

specfem-orkney verify "$BASE"
verify ok: NPROC = 48

[scc@head:~]$ ls -lh "$BASE"
cat "$BASE/timing.json"
cat "$BASE/run.json"
total 2.7M
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:25 bin
-rw-r--r-- 1 scc scc  813 Dec  8 04:27 commands.txt
drwxr-xr-x 3 scc scc 4.0K Dec  8 04:27 DATA
drwxr-xr-x 3 scc scc 4.0K Jan  1  1970 DATA_baseline
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:27 DATABASES_MPI
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 databases.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 databases.stdout
-rw-r--r-- 1 scc scc    0 Dec  8 04:25 mesher.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 04:25 mesher.stdout
-r--r--r-- 1 scc scc 2.7M Jan  1  1970 orkney_map_clean.png
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:36 OUTPUT_FILES
-rw-r--r-- 1 scc scc 5.3K Dec  8 04:36 result.json
-rw-r--r-- 1 scc scc  137 Dec  8 04:25 run.json
drwxr-xr-x 2 scc scc 4.0K Dec  8 04:25 scripts
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 solver.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 04:27 solver.stdout
-rw-r--r-- 1 scc scc   68 Dec  8 04:36 timing.json
{
  "mesher": 104.766,
  "databases": 13.306,
  "solver": 502.745
}
{
  "case": "baseline",
  "ranks": 48,
  "layout": [
    6,
    8
  ],
  "toolchain": "gnu",
  "practice": false,
  "slurm_job": "126"
}

[scc@head:~]$ sacct -j 126 --format=JobID,JobName,State,Elapsed,ExitCode
JobID           JobName      State    Elapsed ExitCode
------------ ---------- ---------- ---------- --------
126          specfem-b+    RUNNING   00:39:45      0:0
126.0          hostname  COMPLETED   00:00:00      0:0
126.1        xmeshfem3D  COMPLETED   00:01:45      0:0
126.2        xgenerate+  COMPLETED   00:00:13      0:0
126.3        xspecfem3D  COMPLETED   00:08:23      0:0

[scc@head:~]$ specfem-orkney-movie --run "$BASE"
(   1.642s) [pvbatch         ]vtkXOpenGLRenderWindow.:1452  WARN| Failed to load GLX. Please install OpenGL drivers.
(   1.643s) [pvbatch         ] vtkEGLRenderWindow.cxx:391   WARN| vtkEGLRenderWindow (0x620c32caef50): Setting an EGL display to device index: -1 require EGL_EXT_device_base EGL_EXT_platform_device EGL_EXT_platform_base extensions
(   1.644s) [pvbatch         ] vtkEGLRenderWindow.cxx:396   WARN| vtkEGLRenderWindow (0x620c32caef50): Attempting to use EGL_DEFAULT_DISPLAY...
(   1.644s) [pvbatch         ] vtkEGLRenderWindow.cxx:401   WARN| vtkEGLRenderWindow (0x620c32caef50): Could not initialize a device. Exiting...
(   1.644s) [pvbatch         ]vtkOpenGLRenderWindow.c:920   WARN| vtkEGLRenderWindow (0x620c32caef50): Failed to initialize OpenGL functions!
(   1.644s) [pvbatch         ]vtkOpenGLRenderWindow.c:939   WARN| vtkEGLRenderWindow (0x620c32caef50): Unable to find a valid OpenGL 3.2 or later implementation. Please update your video card driver to the latest version. If you are using Mesa please make sure you have version 11.2 or later and make sure your driver in Mesa supports OpenGL 3.2 such as llvmpipe or openswr. If you are on windows and using Microsoft remote desktop note that it only supports OpenGL 3.2 with nvidia quadro cards. You can use other remoting software such as nomachine to avoid this issue.
(   1.644s) [pvbatch         ]vtkOSOpenGLRenderWindow:152   WARN| libOSMesa not found. It appears that OSMesa is not installed in your system. Please install the OSMesa library from your distribution's package manager.
(   1.683s) [pvbatch         ]vtkXOpenGLRenderWindow.:1452  WARN| Failed to load GLX. Please install OpenGL drivers.
(   1.683s) [pvbatch         ] vtkEGLRenderWindow.cxx:391   WARN| vtkEGLRenderWindow (0x620c33f0a8f0): Setting an EGL display to device index: -1 require EGL_EXT_device_base EGL_EXT_platform_device EGL_EXT_platform_base extensions
(   1.683s) [pvbatch         ] vtkEGLRenderWindow.cxx:396   WARN| vtkEGLRenderWindow (0x620c33f0a8f0): Attempting to use EGL_DEFAULT_DISPLAY...
(   1.683s) [pvbatch         ] vtkEGLRenderWindow.cxx:401   WARN| vtkEGLRenderWindow (0x620c33f0a8f0): Could not initialize a device. Exiting...
(   1.683s) [pvbatch         ]vtkOpenGLRenderWindow.c:920   WARN| vtkEGLRenderWindow (0x620c33f0a8f0): Failed to initialize OpenGL functions!
(   1.683s) [pvbatch         ]vtkOpenGLRenderWindow.c:939   WARN| vtkEGLRenderWindow (0x620c33f0a8f0): Unable to find a valid OpenGL 3.2 or later implementation. Please update your video card driver to the latest version. If you are using Mesa please make sure you have version 11.2 or later and make sure your driver in Mesa supports OpenGL 3.2 such as llvmpipe or openswr. If you are on windows and using Microsoft remote desktop note that it only supports OpenGL 3.2 with nvidia quadro cards. You can use other remoting software such as nomachine to avoid this issue.
(   1.683s) [pvbatch         ]vtkOSOpenGLRenderWindow:152   WARN| libOSMesa not found. It appears that OSMesa is not installed in your system. Please install the OSMesa library from your distribution's package manager.
(   1.709s) [pvbatch         ]vtkXOpenGLRenderWindow.:1452  WARN| Failed to load GLX. Please install OpenGL drivers.
(   1.709s) [pvbatch         ] vtkEGLRenderWindow.cxx:391   WARN| vtkEGLRenderWindow (0x620c33fc0460): Setting an EGL display to device index: -1 require EGL_EXT_device_base EGL_EXT_platform_device EGL_EXT_platform_base extensions
(   1.709s) [pvbatch         ] vtkEGLRenderWindow.cxx:396   WARN| vtkEGLRenderWindow (0x620c33fc0460): Attempting to use EGL_DEFAULT_DISPLAY...
(   1.709s) [pvbatch         ] vtkEGLRenderWindow.cxx:401   WARN| vtkEGLRenderWindow (0x620c33fc0460): Could not initialize a device. Exiting...
(   1.709s) [pvbatch         ]vtkOpenGLRenderWindow.c:920   WARN| vtkEGLRenderWindow (0x620c33fc0460): Failed to initialize OpenGL functions!
(   1.709s) [pvbatch         ]vtkOpenGLRenderWindow.c:939   WARN| vtkEGLRenderWindow (0x620c33fc0460): Unable to find a valid OpenGL 3.2 or later implementation. Please update your video card driver to the latest version. If you are using Mesa please make sure you have version 11.2 or later and make sure your driver in Mesa supports OpenGL 3.2 such as llvmpipe or openswr. If you are on windows and using Microsoft remote desktop note that it only supports OpenGL 3.2 with nvidia quadro cards. You can use other remoting software such as nomachine to avoid this issue.
(   1.709s) [pvbatch         ]vtkOSOpenGLRenderWindow:152   WARN| libOSMesa not found. It appears that OSMesa is not installed in your system. Please install the OSMesa library from your distribution's package manager.
[head:73484] *** Process received signal ***
[head:73484] Signal: Segmentation fault (11)
[head:73484] Signal code: Address not mapped (1)
[head:73484] Failing at address: (nil)
[head:73484] [ 0] /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/libc.so.6(+0x429f0) [0x787574a429f0]
[head:73484] *** End of error message ***
/nix/store/4lmv670mmhx1as224x99s52c6416xxic-xvfb-run-1+g87f6705/bin/.xvfb-run-wrapped: line 181: 73484 Segmentation fault         (core dumped) DISPLAY=:$SERVERNUM XAUTHORITY=$AUTHFILE "$@"

[scc@head:~]$ find "$BASE" -name '*.mp4' -ls

[scc@head:~]$
The baseline has passed verification, but we've encountered our first major runtime issue: ParaView cannot initialise an OpenGL rendering environment on the head node.

This is entirely separate from SPECFEM3D. We do not need to rerun the baseline.

1. Confirmed baseline results
Phase

Runtime

Exit code

Mesh generation

104.766 s

0:0

Database generation

13.306 s

0:0

Solver

502.745 s

0:0

Total

620.817 s (10m 21s)

All successful

Input verification

Passed

—

Visualisation

Failed

Segmentation fault

The solver's internally measured runtime was 498.55 seconds, while the runner measured 502.745 seconds, including additional execution overhead.

2. What caused the visualisation failure?
ParaView uses VTK (Visualization Toolkit), which requires OpenGL to render the simulation.

Your head node attempted three rendering mechanisms:

Rendering mechanism

Purpose

Result

GLX

OpenGL through an X11 display

Failed

EGL

Rendering without a conventional desktop

Failed

OSMesa

CPU-based off-screen rendering

Library missing

SPECFEM3D simulation data

Successfully generated
ParaView / VTK

GLX

Failed

EGL

Failed

OSMesa

Failed

Segmentation fault (Signal 11)

No MP4 generated
The cluster is a headless environment, meaning it does not have a conventional graphical desktop. Headless rendering is possible, but the necessary graphics libraries must be available.

3. Diagnose before changing anything
Run these commands on the cluster:

ls -ld /run/opengl-driver/lib

find /run/opengl-driver/lib -iname '*GL*' \
  -o -iname '*OSMesa*' 2>/dev/null

find /nix/store -maxdepth 4 \
  \( -name 'libOSMesa.so*' \
  -o -name 'libEGL_mesa.so*' \
  -o -name 'swrast_dri.so' \) 2>/dev/null

Inspect the packaged movie runner:

cat ~/gcroots/specfem-orkney-gnu/bin/specfem-orkney-movie

And inspect the Nix recipe responsible for packaging it:

cd ~/uwc-packages
cat tests/specfem3d/orkney-tools.nix

Send me those outputs. We may already have the required libraries installed but not exposed to ParaView.

Do not rebuild NixOS, reboot the cluster or recompile SPECFEM3D yet.

4. Alternative solution
If fixing headless rendering takes too long, we can transfer the simulation outputs to your Windows laptop and render them using ParaView locally.

The surface movie data is only approximately 50 MB, so transferring it should not be a significant obstacle.

We have two viable approaches:

Approach

Advantage

Fix cluster-side rendering

Retain automated visualisation workflow

Render locally on Windows

Avoid cluster graphics dependency issues

I recommend attempting the cluster-side fix first, with a 15-minute troubleshooting limit before switching approaches.

5. Technical issue log — Issue 003
Field

Description

Problem

ParaView segmentation fault

Signal

11 — invalid memory access

Affected component

VTK/OpenGL rendering

Likely root cause

Missing or inaccessible graphics rendering libraries

Evidence

GLX and EGL initialisation failures; missing OSMesa

Simulation affected?

No

Simulation outputs lost?

No

Baseline rerun required?

No

Resolution

Pending diagnosis

The exact underlying library configuration problem is not confirmed yet.

We're still comfortably ahead of the 14:00 target. The baseline only took approximately ten minutes, so we have sufficient time to resolve this properly without rushing.

[scc@head:~]$ ls -ld /run/opengl-driver/lib
ls: cannot access '/run/opengl-driver/lib': No such file or directory

[scc@head:~]$ find /run/opengl-driver/lib -iname '*GL*' \
  -o -iname '*OSMesa*' 2>/dev/null

[scc@head:~]$ find /nix/store -maxdepth 4 \
  \( -name 'libOSMesa.so*' \
  -o -name 'libEGL_mesa.so*' \
  -o -name 'swrast_dri.so' \) 2>/dev/null

[scc@head:~]$ cat ~/gcroots/specfem-orkney-gnu/bin/specfem-orkney-movie
#!/nix/store/1cyiaq51190ixf0i9zs3rk4wqrfcxsvl-bash-5.3p20/bin/bash
export PATH=/nix/store/7bkyv5w5fwijn8mgsqdqpmcd88gvr520-ffmpeg-9.0.2-bin/bin:$PATH
pv=(/nix/store/mmawdnpvi09gbvzkjvsiyycn37ggrzjy-paraview-6.0.1/bin/pvbatch --force-offscreen-rendering /nix/store/q54nagh0wx0h0cz9h8x5pvc6sblkyzc3-specfem-orkney-gnu-1/libexec/orkney_movie.py --)
if [ -z "${DISPLAY:-}" ] && [ -z "${WAYLAND_DISPLAY:-}" ]; then
  exec /nix/store/4lmv670mmhx1as224x99s52c6416xxic-xvfb-run-1+g87f6705/bin/xvfb-run -a -s '-screen 0 1920x1080x24' "${pv[@]}" "$@"
fi
exec "${pv[@]}" "$@"

[scc@head:~]$

[scc@head:~]$ cd ~/uwc-packages
cat tests/specfem3d/orkney-tools.nix
# specfem-orkney (run/verify/record) and specfem-orkney-movie (pvbatch + ffmpeg) for the organiser's Orkney cases.
{
  lib,
  stdenvNoCC,
  makeWrapper,
  python3,
  scc-results,
  specfem3d,
  paraview,
  ffmpeg,
  xvfb-run,
  pname ? "specfem-orkney",
}: let
  python = python3.withPackages (ps: [ps.h5py ps.numpy]);
in
  stdenvNoCC.mkDerivation {
    inherit pname;
    version = "1";
    dontUnpack = true;
    nativeBuildInputs = [makeWrapper];
    installPhase = ''
      mkdir -p $out/libexec $out/share/specfem3d-orkney
      install -m644 ${./specfem_orkney.py} $out/libexec/specfem_orkney.py
      install -m644 ${./orkney_geo.py} $out/libexec/orkney_geo.py
      install -m644 ${./orkney_movie.py} $out/libexec/orkney_movie.py
      cp -r ${./orkney}/. $out/share/specfem3d-orkney/
      makeWrapper ${python}/bin/python3 $out/bin/specfem-orkney \
        --add-flags $out/libexec/specfem_orkney.py \
        --set SPECFEM_ORKNEY_DATA $out/share/specfem3d-orkney \
        --set SPECFEM_BIN ${specfem3d}/bin --set SPECFEM_PACKAGE ${specfem3d} \
        --set SPECFEM_TOOLCHAIN ${specfem3d.toolchain or "gnu"} \
        --set SPECFEM_MPIRUN ${specfem3d.mpi}/bin/mpirun \
        ${lib.optionalString (specfem3d ? march) "--set SPECFEM_MARCH ${specfem3d.march}"} \
        --prefix PATH : ${lib.makeBinPath [scc-results specfem3d.mpi]}
      # Offscreen: ParaView here is GLX-based, so a headless host (the head) needs Xvfb.
      cat > $out/bin/specfem-orkney-movie <<EOF
      #!${stdenvNoCC.shell}
      export PATH=${lib.makeBinPath [ffmpeg]}:\$PATH
      pv=(${paraview}/bin/pvbatch --force-offscreen-rendering $out/libexec/orkney_movie.py --)
      if [ -z "\''${DISPLAY:-}" ] && [ -z "\''${WAYLAND_DISPLAY:-}" ]; then
        exec ${xvfb-run}/bin/xvfb-run -a -s '-screen 0 1920x1080x24' "\''${pv[@]}" "\$@"
      fi
      exec "\''${pv[@]}" "\$@"
      EOF
      chmod +x $out/bin/specfem-orkney-movie
    '';
    meta.mainProgram = "specfem-orkney";
  }

[scc@head:~/uwc-packages]$
We've narrowed down the issue. The movie runner already uses Xvfb to create a virtual display, but the head node appears to lack the graphics libraries needed to render through that display.

Xvfb alone is not enough. It provides a virtual screen, but we still need an OpenGL implementation to render the images.

Fortunately, we should be able to use Mesa's software rendering without modifying the cluster's permanent configuration.

1. Try a temporary Mesa environment
Run this on the head node:

cd ~/uwc-packages

nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos -c bash

This temporarily makes the graphics packages available without rebuilding NixOS or rebooting.

Once inside the shell, run:

command -v glxinfo

echo "$LD_LIBRARY_PATH"

2. Locate the Mesa libraries
find /nix/store -maxdepth 5 \
  \( -name 'libGLX_mesa.so*' \
  -o -name 'libEGL_mesa.so*' \
  -o -name 'libOSMesa.so*' \
  -o -name 'swrast_dri.so' \) 2>/dev/null

Send me the output before we configure the library paths. Installing the packages into a temporary shell does not necessarily make their shared libraries discoverable by ParaView.

3. What we're trying to achieve
ParaView / VTK

Processes the simulation data
OpenGL

Provides the graphics rendering interface
Mesa / LLVMpipe

Uses the CPU instead of a dedicated GPU
Xvfb

Provides a virtual display
FFmpeg

Encodes rendered frames into an MP4
We do not need a dedicated graphics card to generate the visualisation. Mesa's LLVMpipe implementation can perform OpenGL rendering using the CPU.

4. Technical issue log — Issue 003 update
Field

Finding

Virtual display

Xvfb already provided

System OpenGL driver directory

Missing

Mesa rendering libraries

Not found during initial search

ParaView version

6.0.1

Proposed fix

Temporary Mesa software-rendering environment

Permanent system changes

None

Simulation rerun required

No

Status

Fix pending verification

If the Nix command starts a substantial compilation rather than downloading cached packages, stop it with Ctrl+C. We can switch to local Windows rendering instead.

We should not spend excessive time resolving graphics dependencies when the simulation data itself is already complete and intact.


1 selection
All the code won't break anything right?
The whole nix approach and the items that are already packaged are what puts the team at anadvantage and i just wanna make sure your'e certain nothing will break wi these commands
Yes, the commands I provided are low-risk, but I cannot guarantee zero risk on a live competition cluster. Preserving your team's existing Nix environment is a priority.

The advantage of Nix is that packages are stored in isolated, immutable paths under /nix/store. Adding another package does not ordinarily overwrite existing packages.

What the commands affect
Component

Affected?

Existing benchmark binaries

No

cluster-configuration.nix

No

flake.nix

No

flake.lock

No

Slurm configuration

No

Existing benchmark results

No

Git repository contents

No

Permanent system configuration

No

Nix store disk usage

Yes

Temporary shell environment

Yes

The only concerns are additional disk usage, potential compilation resource consumption and downloading dependencies.

A safer approach
Before entering the temporary environment, preview what Nix intends to do:

nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos --dry-run

Send me the output before proceeding. This lets us check whether Nix intends to download cached packages or compile substantial dependencies.

One limitation of my previous command is that nixpkgs# may resolve to a different Nixpkgs revision from your team's pinned repository. It will not replace your existing packages, but using the team's pinned revision would be preferable for reproducibility.

What we will avoid
sudo nixos-rebuild switch

nix flake update

nix-collect-garbage

Modifying existing benchmark packages.

Changing global library paths.

Rebooting any nodes.

Any graphics environment changes we make will be isolated to a temporary shell, which you can leave using exit.

If fixing ParaView requires permanent system changes, we'll render the visualisation on your Windows laptop instead. There is no reason to compromise a working competition cluster to resolve a graphics dependency issue.

[scc@head:~/uwc-packages]$ nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos --dry-run
error: unrecognised flag '--dry-run'
Try 'nix --help' for more information.

[scc@head:~/uwc-packages]$
My mistake — nix shell does not support --dry-run. Use nix build instead to preview the dependencies without building them.

Run:

nix build nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos --dry-run --no-link

--dry-run: previews what would be downloaded or built.

--no-link: prevents creating a result symlink in your repository.

This will not install the requested packages, modify your benchmark binaries or change your cluster configuration. It may fetch package metadata for evaluation.

Send me the output before proceeding. We'll check the download size and whether any compilation is required.

The previous failed command made no changes to your cluster configuration.

[scc@head:~/uwc-packages]$ nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos --dry-run
error: unrecognised flag '--dry-run'
Try 'nix --help' for more information.

[scc@head:~/uwc-packages]$ nix build nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos --dry-run --no-link
these 5 paths will be fetched (159.7 MiB download, 883.5 MiB unpacked):
  /nix/store/bld4rqdb22yp1kh6jalvxc613j5ar8ic-libdisplay-info-0.4.0
  /nix/store/3js83frkk8y8y31s8lkvlcwjci1qm0bd-libxshmfence-1.3.3
  /nix/store/sd4dkww7g83idwar4j79bnj47v8x7djk-llvm-21.1.8-lib
  /nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1
  /nix/store/jk6ylr4gfnxxq45zw9gxlzxb4w0wmllq-mesa-demos-9.0.0

[scc@head:~/uwc-packages]$
This is a favourable result. Nix has confirmed that all five required paths are available from the binary cache.

Resource

Requirement

Download size

159.7 MiB

Additional Nix store space

883.5 MiB

Packages to fetch

5

Compilation required

None

Existing packages replaced

None

Permanent configuration changes

None

1. Check available disk space
df -h /nix/store

If you have several gigabytes available, proceed.

2. Enter the temporary environment
nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos -c bash

3. Locate the rendering libraries
Once inside the shell, run:

command -v glxinfo

find /nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1 \
  \( -name 'libGLX_mesa.so*' \
  -o -name 'libEGL_mesa.so*' \
  -o -name 'libOSMesa.so*' \
  -o -name 'swrast_dri.so' \)

Send me the output.

Your team's existing Nix packages and benchmark results will remain untouched. The additional packages will coexist alongside them in the Nix store.

We have confirmed that the dependencies are available, but we have not yet confirmed that ParaView can use them successfully. We will test that before making any further changes.

[scc@head:~/uwc-packages]$ df -h /nix/store
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb3       438G   44G  372G  11% /nix/store

[scc@head:~/uwc-packages]$ nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos -c bash

[scc@head:~/uwc-packages]$ command -v glxinfo

find /nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1 \
  \( -name 'libGLX_mesa.so*' \
  -o -name 'libEGL_mesa.so*' \
  -o -name 'libOSMesa.so*' \
  -o -name 'swrast_dri.so' \)
/nix/store/jk6ylr4gfnxxq45zw9gxlzxb4w0wmllq-mesa-demos-9.0.0/bin/glxinfo
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/libEGL_mesa.so.0.0.0
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/libGLX_mesa.so.0.0.0
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/libGLX_mesa.so
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/libGLX_mesa.so.0
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/dri/swrast_dri.so
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/libEGL_mesa.so.0
/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1/lib/libEGL_mesa.so

[scc@head:~/uwc-packages]$
Excellent. The Mesa libraries are now available, and you still have 372 GB of free disk space.

We can now test software rendering without modifying any existing packages.

1. Configure temporary rendering variables
Run these inside your current temporary Nix shell:

MESA=/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1

export LD_LIBRARY_PATH="$MESA/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LIBGL_DRIVERS_PATH="$MESA/lib/dri"
export LIBGL_ALWAYS_SOFTWARE=1
export __GLX_VENDOR_LIBRARY_NAME=mesa

These variables apply only to the current shell and its child processes.

Variable

Purpose

LD_LIBRARY_PATH

Helps applications locate Mesa libraries

LIBGL_DRIVERS_PATH

Locates software rendering drivers

LIBGL_ALWAYS_SOFTWARE

Forces CPU-based rendering

__GLX_VENDOR_LIBRARY_NAME

Selects Mesa as the OpenGL provider

2. Test OpenGL before running ParaView
/nix/store/4lmv670mmhx1as224x99s52c6416xxic-xvfb-run-1+g87f6705/bin/xvfb-run \
  -a -s '-screen 0 1920x1080x24' glxinfo -B

Ideally, we should see something resembling:

direct rendering: Yes
OpenGL vendor string: Mesa
OpenGL renderer string: llvmpipe
OpenGL core profile version string: 4.5
The exact version may differ. The important part is that OpenGL initialises successfully using software rendering.

3. Safety status
Existing benchmark packages remain unchanged.

No Nix configuration files have been edited.

No permanent environment variables have been changed.

No Slurm configuration has been modified.

Baseline results remain intact.

Running exit will discard the temporary environment variables when you leave this shell.

Send me the glxinfo -B output before attempting the movie again. Mesa is now available, but successful rendering has not yet been verified.

Failed

1 selection
Alright, bfore I run this let's air out some stuff.

Doesn't creating a temporary nix shell mean the compute nodes won't get the required / newly downloaded dependencies?


And another question before proceeding


I was under the impression that the benchmark had stopped running and took ~8 min but when I just now ran 


[scc@head:~/uwc-packages]$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
               126      main specfem-      scc  R    1:06:22      3 compute[1-2],head

[scc@head:~/uwc-packages]$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
               126      main specfem-      scc  R    1:10:39      3 compute[1-2],head

[scc@head:~/uwc-packages]$ find /nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1   \( -name 'libGLX_mesa.so*'   -o -name 'libEGL_mesa.so*'   -o -name 'libOSMesa.so*'   -o -name 'swrast_dri.so' \)

and in the tmux terminal 

Both are valid concerns. There is an important distinction between installing dependencies on a cluster and allocating cluster resources through Slurm.

1. Will the compute nodes receive the new Nix dependencies?
Not automatically. Creating a temporary Nix shell on the head node does not automatically create that environment on compute1 and compute2.

Unless /nix/store is shared or your team has configured package distribution, the newly downloaded packages will only be available on the head node.

However, for this particular task, the compute nodes do not need Mesa.

Cluster architecture for SPECFEM3D
Head node

16 MPI ranks

Mesa + ParaView + FFmpeg

Visualisation takes place here

compute1

16 MPI ranks

No Mesa required
compute2

16 MPI ranks

No Mesa required
The numerical simulation uses all three nodes, whereas the packaged movie runner invokes ParaView locally on the head node.

We are not modifying SPECFEM3D's dependencies. We are providing a separate application with graphics libraries.

Your team's original reproducible Nix packaging remains intact, although we should document this temporary rendering workaround if it succeeds.

2. Why is Slurm still running after an hour?
The benchmark has finished. What you are seeing is the Slurm resource allocation, not the benchmark itself.

Remember that we used salloc to reserve all three nodes for six hours.

There are two separate concepts:

Concept

Meaning

Current status

Slurm allocation

Reservation of computing resources

Running

Slurm job step

Actual program executing on those resources

Completed

Your allocation is job 126. The programs executed inside it are individual job steps.

Job 126 — Resource allocation

Still active · Three nodes reserved

Hostname test

Step 126.0 · Completed
0s

Mesh generation

Step 126.1 · Completed
1m 45s

Database generation

Step 126.2 · Completed
13s

SPECFEM3D solver

Step 126.3 · Completed
8m 23s

Reserved resources awaiting next task

Allocation remains active
Think of it like booking a laboratory for six hours. Your experiment took ten minutes, but the laboratory is still reserved for you.

Verify this yourself
Run:

squeue --steps -j 126

If it returns only the column headings, no Slurm job steps are currently executing under that allocation.

You can also run:

sacct -j 126 --format=JobID,JobName,State,Elapsed,ExitCode

This will distinguish the running allocation from the completed benchmark steps.

To check how much reservation time remains:

squeue -j 126 -o "%.8i %.10T %.12M %.12l %.12L"

3. Should we stop the allocation?
Not yet. We can reuse it for the heavy benchmark.

However, because we requested an exclusive allocation, all three nodes remain reserved even when no benchmark is executing. Other teammates cannot ordinarily submit competing jobs onto those reserved nodes.

4. Which terminal should you use?
Terminal

Purpose

Original tmux terminal

Slurm allocation and numerical benchmarks

Second SSH terminal

Temporary Mesa environment and visualisation

Local Windows/WSL terminal

File transfers and alternative rendering

Keep the Mesa environment separate from the original tmux terminal. This prevents the temporary LD_LIBRARY_PATH and graphics variables from interfering with the MPI and numerical libraries used by your benchmark.

You can now proceed with the Mesa environment variables and glxinfo test in your second SSH terminal. We have not yet verified that Mesa will resolve the ParaView failure, but the proposed test does not require changing the compute nodes or your team's existing benchmark packages.

[scc@head:~/uwc-packages]$ squeue -j 126 -o "%.8i %.10T %.12M %.12l %.12L"
   JOBID      STATE         TIME   TIME_LIMIT    TIME_LEFT
     126    RUNNING      1:24:10      6:00:00      4:35:50

[scc@head:~/uwc-packages]$ MESA=/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1

export LD_LIBRARY_PATH="$MESA/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LIBGL_DRIVERS_PATH="$MESA/lib/dri"
export LIBGL_ALWAYS_SOFTWARE=1
export __GLX_VENDOR_LIBRARY_NAME=mesa

[scc@head:~/uwc-packages]$ /nix/store/4lmv670mmhx1as224x99s52c6416xxic-xvfb-run-1+g87f6705/bin/xvfb-run \
  -a -s '-screen 0 1920x1080x24' glxinfo -B
name of display: :99
display: :99  screen: 0
direct rendering: Yes
Extended renderer info (GLX_MESA_query_renderer):
    Vendor: Mesa (0xffffffff)
    Device: llvmpipe (LLVM 21.1.8, 256 bits) (0xffffffff)
    Version: 26.3.1
    Accelerated: no
    Video memory: 64067MB
    Unified memory: yes
    Preferred profile: core (0x1)
    Max core profile version: 4.6
    Max compat profile version: 4.6
    Max GLES1 profile version: 1.1
    Max GLES[23] profile version: 3.2
Memory info (GL_ATI_meminfo):
    VBO free memory - total: 0 MB, largest block: 0 MB
    VBO free aux. memory - total: 61630 MB, largest block: 61630 MB
    Texture free memory - total: 0 MB, largest block: 0 MB
    Texture free aux. memory - total: 61630 MB, largest block: 61630 MB
    Renderbuffer free memory - total: 0 MB, largest block: 0 MB
    Renderbuffer free aux. memory - total: 61630 MB, largest block: 61630 MB
Memory info (GL_NVX_gpu_memory_info):
    Dedicated video memory: 0 MB
    Total available memory: 64067 MB
    Currently available dedicated video memory: 0 MB
OpenGL vendor string: Mesa
OpenGL renderer string: llvmpipe (LLVM 21.1.8, 256 bits)
OpenGL core profile version string: 4.6 (Core Profile) Mesa 26.3.1
OpenGL core profile shading language version string: 4.60
OpenGL core profile context flags: (none)
OpenGL core profile profile mask: core profile

OpenGL version string: 4.6 (Compatibility Profile) Mesa 26.3.1
OpenGL shading language version string: 4.60
OpenGL context flags: (none)
OpenGL profile mask: compatibility profile

OpenGL ES profile version string: OpenGL ES 3.2 Mesa 26.3.1
OpenGL ES profile shading language version string: OpenGL ES GLSL ES 3.20


[scc@head:~/uwc-packages]$
The OpenGL test passed successfully. Mesa is now providing software-based rendering on the head node without requiring a dedicated GPU or permanent NixOS configuration changes.

1. Confirmed graphics environment
Component

Result

Mesa version

26.3.1

LLVM version

21.1.8

OpenGL version

4.6

ParaView minimum requirement

OpenGL 3.2

Renderer

LLVMpipe

Direct rendering

Yes

Hardware acceleration

No — CPU rendering

Virtual display

Working

Permanent configuration changes

None

Accelerated: no is expected because we are deliberately using CPU-based rendering.

2. Retry the visualisation
Run the following in your second SSH terminal, inside the temporary Mesa shell:

export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

specfem-orkney-movie --run "$BASE"

Once it finishes, check for the MP4:

find "$BASE" -name '*.mp4' -ls

Do not run these commands in your original tmux terminal. We want to keep the graphics environment isolated from the numerical benchmark environment.

3. Current competition progress
Baseline simulation

Completed

Baseline input verification

Passed

OpenGL troubleshooting

Test passed

Visualisation rendering

Ready to retry

Heavy simulation

Pending

Submission preparation

Pending

Slurm allocation time remaining at last check
4h 35m 50s
76.6% of the original allocation remaining
4. Technical issue log — Issue 003
Field

Finding

Root cause

Missing or inaccessible OpenGL rendering libraries

Solution

Isolated Nix environment containing Mesa

Rendering mechanism

LLVMpipe through Xvfb

OpenGL validation

Passed

Existing benchmark packages modified

None

NixOS rebuild required

No

Compute node modifications

None

Status

Awaiting successful ParaView rendering

The graphics test confirms that OpenGL works in the temporary environment. We still need to verify that ParaView itself can use it and generate the required MP4.

Once that succeeds, we can proceed to the heavy benchmark using the original, untouched tmux environment.

 Think it worked 


[scc@head:~/uwc-packages]$ export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

specfem-orkney-movie --run "$BASE"
wrote /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/movie/orkney-surface.mp4 (77 frames, peak |u| = 0.0133)

[scc@head:~/uwc-packages]$ find "$BASE" -name '*.mp4' -ls
 18878622    732 -rw-r--r--   1 scc      scc        749398 Dec  8 05:35 /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/movie/orkney-surface.mp4

[scc@head:~/uwc-packages]$
It worked. ParaView successfully rendered all 77 frames and FFmpeg produced the MP4.

orkney-surface.mp4

Successfully generated at 05:35
Frames rendered
77
File size
732 KiB
Peak displacement magnitude
0.0133
Rendering backend
LLVMpipe

1. Download and inspect the video
Open a new local WSL terminal, not an SSH terminal, and run:

scp scc@100.72.53.58:/home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/movie/orkney-surface.mp4 /mnt/c/Users/Mcpet/Downloads/

Open it using Windows:

explorer.exe 'C:\Users\Mcpet\Downloads\orkney-surface.mp4'

Check that the animation plays correctly, the map is visible, the stations and earthquake source are marked, and the seismic waves are clearly visible.

2. Record the completed baseline
In your second SSH terminal, run:

specfem-orkney record "$BASE"

This should update the recorded baseline results following visualisation.

3. Prepare the heavy benchmark
Return to your original tmux terminal, where the Slurm allocation is active and the Mesa environment variables have not been introduced.

Check the allocation:

echo "$SLURM_JOB_ID"

squeue -j 126 -o "%.8i %.10T %.12M %.12l %.12L"

We expect job ID 126.

Once you have inspected the video, we can launch the heavy benchmark:

HEAVY="$UWC_NIX_WORK/results/specfem3d/heavy-$(date +%Y%m%d-%H%M%S)"

specfem-orkney run orkney-heavy \
  --ranks 48 \
  --nodes 3 \
  --run-dir "$HEAVY" \
  --keep-databases

The runner should apply the prescribed heavy benchmark parameters and check the timestep stability condition before executing the solver.

4. Competition progress
Baseline simulation

Completed
2%

Visualisation

Rendered; inspection pending
4%

Heavy simulation

Ready to launch
4%

Tasks executed by competition weighting
6 / 10 percentage points
Not yet officially awarded
5. Updated technical issue log
Issue

Status

001 — HDF5 datatype incompatibility

Technically resolved; organiser approval pending

002 — Unsupported Slurm flag

Resolved

003 — ParaView OpenGL segmentation fault

Resolved

Existing Nix benchmark packages modified

None during rendering fix

Permanent system configuration changes

None

Cluster reboot required

No

The Mesa workaround has successfully preserved your team's existing Nix packaging. We should document the exact Mesa version, store path and environment variables for reproducibility.

The remaining uncertainties are the visual quality of the MP4, the heavy benchmark's stability and runtime, and organiser approval of the HDF5 patch.

While we wait, let's do some role playing. I'm the judge and you're me.

Hi pride

Briefly tell me about your cluster design, why you went with it, which os and why.
How did you find the boot up process?
Any benchmark you worked on?
Briefly tell me about it
Any problems you encountered?
And how'd you go about fixing those?
Why that approach? weren't there any other alternatives?

Then after role playing show me how to checkup on the benchmark

Mock interview — SCC26
I'll answer as you, keeping the responses natural enough for a face-to-face discussion rather than sounding like a memorised technical report.

Judge: Hi Pride. Briefly tell me about your cluster design, why you went with it, which OS you chose and why.

Hi. Our cluster consists of three nodes, one head node and two compute nodes, providing a total of 48 physical CPU cores.

We use Slurm for workload scheduling, MPI for distributed computation and NFS for shared file access.

One of the distinguishing features of our cluster is our Nix-based approach, with NixOS running on the head node. We chose Nix because of three main advantages: reproducibility, dependency isolation and declarative configuration.

Traditional software installations can introduce dependency conflicts, particularly when working with different compilers and MPI implementations. Nix allows us to maintain separate software environments without overwriting existing dependencies.

This means we can experiment with different benchmark configurations while maintaining a stable cluster environment.

Judge: How did you find the boot-up process?

The initial setup was challenging because of the number of components that needed to work together, including networking, shared storage, software distribution and Slurm.

However, our declarative approach reduced the amount of manual configuration required.

Instead of individually installing every dependency, we could rely on predefined configurations and packaged applications.

Once the cluster was operational, we verified communication between nodes, resource availability and distributed execution through Slurm.

Judge: Any benchmarks you worked on?

My primary benchmark was SPECFEM3D Cartesian, specifically the Orkney earthquake simulation.

I worked on its execution across all three nodes, validating the results, troubleshooting dependencies and generating the scientific visualisation required for submission.

Judge: Briefly tell me about it.

SPECFEM3D is a scientific application that simulates seismic wave propagation through three-dimensional geological structures using the spectral element method.

Our benchmark consists of three computational stages:

xmeshfem3D

Discretises the geological domain into mesh elements
xgenerate_databases

Prepares material properties and numerical data for the solver
xspecfem3D

Numerically simulates seismic wave propagation
ParaView and FFmpeg

Visualises the resulting seismic wave propagation
We distributed the workload across 48 MPI ranks, with 16 ranks on each node, using a spatial decomposition of six by eight.

Our baseline simulation completed all 7700 time steps in approximately eight minutes and eighteen seconds of internal solver time.

Judge: Any problems you encountered?

We encountered two significant technical problems.

The first was a compatibility issue between SPECFEM3D v4.1.1 and HDF5 1.14.6.

The application incorrectly resized an integer datatype based on the length of its attribute name, which caused HDF5 to reject the attribute during mesh generation.

The second problem occurred during visualisation. Although the simulation completed successfully, ParaView could not initialise OpenGL on our headless server, resulting in a segmentation fault.

Judge: And how did you go about fixing those?

For the HDF5 issue, our team investigated the source code and identified an existing upstream fix.

We backported that specific fix to the competition-required version rather than upgrading the entire application.

The patch corrects the storage of integer metadata without modifying the numerical solver or physical simulation parameters. We retained the patch for transparency and organiser review.

For the visualisation issue, I examined the error messages and identified that GLX, EGL and OSMesa were failing to provide a working rendering environment.

I inspected our packaged ParaView wrapper and confirmed that it already used Xvfb, but the necessary Mesa rendering libraries were unavailable.

I then created an isolated Nix environment containing Mesa, configured software rendering through LLVMpipe and verified OpenGL functionality using glxinfo.

Once OpenGL 4.6 was confirmed to be working, I reran ParaView and successfully generated the 77-frame MP4 animation.

Judge: Why that approach? Weren't there any other alternatives?

Yes, there were several alternatives.

For the HDF5 issue, we could have investigated using an older compatible HDF5 version or upgrading SPECFEM3D. However, upgrading SPECFEM3D would conflict with the prescribed version, while changing HDF5 would require rebuilding and validating the relevant software dependencies.

The upstream patch was a targeted solution, although its competition eligibility requires organiser approval.

For the rendering issue, we could have installed graphics drivers system-wide, rebuilt NixOS or transferred the simulation data to a Windows laptop and rendered it locally.

However, I wanted to preserve the cluster's existing configuration and automated workflow.

Using an isolated Nix environment allowed me to solve the problem without modifying existing benchmark packages, rebuilding the operating system or restarting any nodes.

This demonstrates one of the advantages of our Nix-based cluster design: we can troubleshoot individual applications without compromising the wider software environment.

Technical figures to memorise
Metric

Value

Cluster nodes

3

Physical CPU cores

48

MPI ranks

48

Ranks per node

16

Spatial decomposition

6 × 8

SPECFEM3D version

4.1.1

HDF5 version

1.14.6

ParaView version

6.0.1

Mesa version

26.3.1

OpenGL version

4.6

Baseline time steps

7700

Heavy time steps

6000

Baseline solver time

498.55 s

Total baseline execution time

620.817 s

Animation frames

77

Seismic receivers

5

Be careful to distinguish the work you personally performed from the work your teammates performed. The answers about the boot-up experience should also be adjusted to reflect what you actually experienced.

Checking the heavy benchmark
Assuming you have already launched the heavy benchmark, open your second SSH terminal.

Step 1 — Check which stage is running
squeue --steps -j 126

Program displayed

Meaning

xmeshfem3D

Generating the mesh

xgenerate

Generating databases

xspecfem

Running the simulation

No active steps

Check whether execution finished or failed

Step 2 — Locate the heavy benchmark directory
HEAVY=$(ls -td "$HOME"/uwc-nix-work/results/specfem3d/heavy-* | head -n 1)

echo "$HEAVY"

Step 3 — Check the generated files
ls -lh "$HEAVY"

ls -lh "$HEAVY/OUTPUT_FILES"

Step 4 — Check numerical stability
grep -iE 'time step|stability|courant' \
  "$HEAVY/OUTPUT_FILES/output_generate_databases.txt" | tail -n 25

We expect the maximum suggested timestep to be approximately 0.0036 seconds, which should be greater than our prescribed timestep of 0.00275 seconds.

Step 5 — Check simulation progress
If the solver has started:

tail -n 40 "$HEAVY/OUTPUT_FILES/output_solver.txt"

Or monitor it continuously:

tail -f "$HEAVY/OUTPUT_FILES/output_solver.txt"

Step 6 — Check memory consumption
sstat -a -j 126 \
  --format=JobID,AveCPU,AveRSS,MaxRSS,MaxRSSTask

This is particularly important because the heavy benchmark uses a substantially larger mesh.

Step 7 — Check remaining allocation time
squeue -j 126 -o "%.8i %.10T %.12M %.12l %.12L"

All these monitoring commands are read-only. They will not interrupt the simulation or modify your Nix environment.

Send me the outputs from steps 1, 4 and 5 first. Those will tell us whether the heavy benchmark has successfully reached the solver and how long it is expected to take.

How long do you thuink it's gonna run for?
I'd estimate 30–60 minutes for the entire heavy benchmark, assuming there are no memory or numerical stability issues.

Based on our baseline results:

Stage

Baseline (actual)

Heavy (estimated)

Mesh generation

1m 45s

5–10 min

Database generation

13s

1–3 min

Solver

8m 23s

25–45 min

Total

10m 21s

31–58 min

The heavy benchmark doubles the horizontal mesh resolution in both directions, but reduces the number of time steps from 7700 to 6000. It also disables movie and shakemap generation, reducing some I/O overhead.

The vertical mesh changes and MPI communication overhead make the exact runtime uncertain.

Get a more accurate estimate
Once the solver starts, run:

HEAVY=$(ls -td "$HOME"/uwc-nix-work/results/specfem3d/heavy-* | head -n 1)

tail -n 40 "$HEAVY/OUTPUT_FILES/output_solver.txt"

SPECFEM3D will calculate its own estimated remaining runtime based on actual performance.

If you launched it around 05:45, I would provisionally expect completion between 06:15 and 06:45.

That leaves us over seven hours before your 14:00 target for validation, documentation, organiser approval and potential performance optimisation.

What's the output of the benchmark gonna be?
The heavy SPECFEM3D benchmark produces two main results: scientific simulation data and a measured execution time.

Unlike HPL, which produces a GFLOPS score, SPECFEM3D is a real-world scientific application benchmark.

1. Scientific output
The primary output is seismograms.h5, containing the simulated seismic waveforms recorded at five seismic stations:

ORKN

KLER

STIL

POTC

VILJ

Each station records ground displacement over time.


Illustrative seismograms, not your actual benchmark data.
The heavy benchmark calculates 6000 time steps at intervals of 0.00275 seconds, representing 16.5 seconds of simulated time advancement.

2. Performance output
The main performance metric is how quickly your cluster completes the prescribed simulation correctly.

The final solver log should contain something similar to:

Time steps done = 6000 out of 6000
Time steps remaining = 0
We have done 100.000000 %

Writing the seismograms
Total number of receivers collected is 5 out of 5
Total number of time steps written: 6000

Time loop finished. Timing info:
Total elapsed time in seconds = ...

End of the simulation
The lower the valid solver runtime, the better the performance.

3. Expected output files
File

Purpose

seismograms.h5

Scientific waveform data

output_meshfem3D.txt

Mesh generation results

output_generate_databases.txt

Database generation and stability information

output_solver.txt

Simulation progress and execution time

timing.json

Recorded execution times for each stage

result.json

Benchmark result metadata

run.json

Execution configuration

commands.txt

Exact execution commands for reproducibility

Unlike the baseline, the heavy benchmark does not require another animation or shakemap.

4. How it differs from other benchmarks
Benchmark

Primary performance metric

HPL

GFLOPS — higher is better

HPCG

GFLOPS — higher is better

STREAM

Memory bandwidth — higher is better

IO500

Storage performance score — higher is better

SPECFEM3D

Solver execution time — lower is better

SPECFEM3D effectively tests how well your cluster handles a real scientific workload, including floating-point computation, memory access and communication between distributed MPI processes.

We will still need to validate the generated scientific data and obtain organiser approval for the HDF5 patch before treating the result as officially eligible.

I thoink it's done


[scc@head:~/uwc-packages]$ tail -n 40 "$HEAVY/OUTPUT_FILES/output_solver.txt"
tail: cannot open '/OUTPUT_FILES/output_solver.txt' for reading: No such file or directory

[scc@head:~/uwc-packages]$ HEAVY=$(ls -td "$HOME"/uwc-nix-work/results/specfem3d/heavy-* | head -n 1)

echo "$HEAVY"
/home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922

[scc@head:~/uwc-packages]$ ls -lh "$HEAVY"
total 2.7M
drwxr-xr-x 2 scc scc 4.0K Dec  8 05:39 bin
-rw-r--r-- 1 scc scc  795 Dec  8 05:41 commands.txt
drwxr-xr-x 3 scc scc 4.0K Dec  8 05:42 DATA
drwxr-xr-x 3 scc scc 4.0K Jan  1  1970 DATA_baseline
drwxr-xr-x 2 scc scc 4.0K Dec  8 05:42 DATABASES_MPI
-rw-r--r-- 1 scc scc    0 Dec  8 05:39 databases.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 05:39 databases.stdout
-rw-r--r-- 1 scc scc    0 Dec  8 05:39 mesher.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 05:39 mesher.stdout
-r--r--r-- 1 scc scc 2.7M Jan  1  1970 orkney_map_clean.png
drwxr-xr-x 2 scc scc 4.0K Dec  8 06:08 OUTPUT_FILES
-rw-r--r-- 1 scc scc 4.5K Dec  8 06:08 result.json
-rw-r--r-- 1 scc scc  134 Dec  8 05:39 run.json
drwxr-xr-x 2 scc scc 4.0K Dec  8 05:39 scripts
-rw-r--r-- 1 scc scc    0 Dec  8 05:41 solver.stderr
-rw-r--r-- 1 scc scc    0 Dec  8 05:41 solver.stdout
-rw-r--r-- 1 scc scc   68 Dec  8 06:08 timing.json

[scc@head:~/uwc-packages]$ ls -lh "$HEAVY/OUTPUT_FILES"
total 960K
-rw-r--r-- 1 scc scc  740 Dec  8 05:39 mesh_quality_histogram.txt
-rw-r--r-- 1 scc scc  13K Dec  8 05:41 output_generate_databases.txt
-rw-r--r-- 1 scc scc   79 Dec  8 05:42 output_list_sources.txt
-rw-r--r-- 1 scc scc  565 Dec  8 05:42 output_list_stations.txt
-rw-r--r-- 1 scc scc  15K Dec  8 05:39 output_meshfem3D.txt
-rw-r--r-- 1 scc scc  58K Dec  8 06:08 output_solver.txt
-rw-r--r-- 1 scc scc  311 Dec  8 05:39 plot_mesh_quality_histogram.gnu
-rw-r--r-- 1 scc scc 206K Dec  8 05:42 plot_source_time_function.txt
-rw-r--r-- 1 scc scc 380K Dec  8 06:08 seismograms.h5
-rw-r--r-- 1 scc scc  430 Dec  8 05:42 sr.vtk
-rw-r--r-- 1 scc scc   27 Dec  8 05:42 starttimeloop.txt
-rw-r--r-- 1 scc scc  207 Dec  8 05:41 surface_from_mesher.h
-rw-r--r-- 1 scc scc 1010 Dec  8 05:42 timestamp000005
-rw-r--r-- 1 scc scc  764 Dec  8 05:42 timestamp000100
-rw-r--r-- 1 scc scc  764 Dec  8 05:43 timestamp000200
-rw-r--r-- 1 scc scc  764 Dec  8 05:43 timestamp000300
-rw-r--r-- 1 scc scc  764 Dec  8 05:43 timestamp000400
-rw-r--r-- 1 scc scc  764 Dec  8 05:44 timestamp000500
-rw-r--r-- 1 scc scc  764 Dec  8 05:44 timestamp000600
-rw-r--r-- 1 scc scc  764 Dec  8 05:45 timestamp000700
-rw-r--r-- 1 scc scc  764 Dec  8 05:45 timestamp000800
-rw-r--r-- 1 scc scc  764 Dec  8 05:46 timestamp000900
-rw-r--r-- 1 scc scc  764 Dec  8 05:46 timestamp001000
-rw-r--r-- 1 scc scc  764 Dec  8 05:46 timestamp001100
-rw-r--r-- 1 scc scc  764 Dec  8 05:47 timestamp001200
-rw-r--r-- 1 scc scc  764 Dec  8 05:47 timestamp001300
-rw-r--r-- 1 scc scc  764 Dec  8 05:48 timestamp001400
-rw-r--r-- 1 scc scc  764 Dec  8 05:48 timestamp001500
-rw-r--r-- 1 scc scc  764 Dec  8 05:49 timestamp001600
-rw-r--r-- 1 scc scc  764 Dec  8 05:49 timestamp001700
-rw-r--r-- 1 scc scc  764 Dec  8 05:49 timestamp001800
-rw-r--r-- 1 scc scc  764 Dec  8 05:50 timestamp001900
-rw-r--r-- 1 scc scc  764 Dec  8 05:50 timestamp002000
-rw-r--r-- 1 scc scc  764 Dec  8 05:51 timestamp002100
-rw-r--r-- 1 scc scc  764 Dec  8 05:51 timestamp002200
-rw-r--r-- 1 scc scc  764 Dec  8 05:52 timestamp002300
-rw-r--r-- 1 scc scc  764 Dec  8 05:52 timestamp002400
-rw-r--r-- 1 scc scc  764 Dec  8 05:52 timestamp002500
-rw-r--r-- 1 scc scc  764 Dec  8 05:53 timestamp002600
-rw-r--r-- 1 scc scc  764 Dec  8 05:53 timestamp002700
-rw-r--r-- 1 scc scc  764 Dec  8 05:54 timestamp002800
-rw-r--r-- 1 scc scc  764 Dec  8 05:54 timestamp002900
-rw-r--r-- 1 scc scc  764 Dec  8 05:55 timestamp003000
-rw-r--r-- 1 scc scc  764 Dec  8 05:55 timestamp003100
-rw-r--r-- 1 scc scc  764 Dec  8 05:55 timestamp003200
-rw-r--r-- 1 scc scc  764 Dec  8 05:56 timestamp003300
-rw-r--r-- 1 scc scc  764 Dec  8 05:56 timestamp003400
-rw-r--r-- 1 scc scc  764 Dec  8 05:57 timestamp003500
-rw-r--r-- 1 scc scc  764 Dec  8 05:57 timestamp003600
-rw-r--r-- 1 scc scc  764 Dec  8 05:58 timestamp003700
-rw-r--r-- 1 scc scc  764 Dec  8 05:58 timestamp003800
-rw-r--r-- 1 scc scc  764 Dec  8 05:58 timestamp003900
-rw-r--r-- 1 scc scc  764 Dec  8 05:59 timestamp004000
-rw-r--r-- 1 scc scc  764 Dec  8 05:59 timestamp004100
-rw-r--r-- 1 scc scc  764 Dec  8 06:00 timestamp004200
-rw-r--r-- 1 scc scc  764 Dec  8 06:00 timestamp004300
-rw-r--r-- 1 scc scc  764 Dec  8 06:01 timestamp004400
-rw-r--r-- 1 scc scc  764 Dec  8 06:01 timestamp004500
-rw-r--r-- 1 scc scc  764 Dec  8 06:02 timestamp004600
-rw-r--r-- 1 scc scc  764 Dec  8 06:02 timestamp004700
-rw-r--r-- 1 scc scc  764 Dec  8 06:02 timestamp004800
-rw-r--r-- 1 scc scc  764 Dec  8 06:03 timestamp004900
-rw-r--r-- 1 scc scc  764 Dec  8 06:03 timestamp005000
-rw-r--r-- 1 scc scc  764 Dec  8 06:04 timestamp005100
-rw-r--r-- 1 scc scc  764 Dec  8 06:04 timestamp005200
-rw-r--r-- 1 scc scc  764 Dec  8 06:05 timestamp005300
-rw-r--r-- 1 scc scc  764 Dec  8 06:05 timestamp005400
-rw-r--r-- 1 scc scc  764 Dec  8 06:05 timestamp005500
-rw-r--r-- 1 scc scc  764 Dec  8 06:06 timestamp005600
-rw-r--r-- 1 scc scc  764 Dec  8 06:06 timestamp005700
-rw-r--r-- 1 scc scc  764 Dec  8 06:07 timestamp005800
-rw-r--r-- 1 scc scc  764 Dec  8 06:07 timestamp005900
-rw-r--r-- 1 scc scc  686 Dec  8 06:08 timestamp006000
-rw-r--r-- 1 scc scc 1.7K Dec  8 05:41 values_from_mesher.h

[scc@head:~/uwc-packages]$ grep -iE 'time step|stability|courant' \
  "$HEAVY/OUTPUT_FILES/output_generate_databases.txt" | tail -n 25
 *** Maximum suggested time step =    3.59999994E-03
 total number of time steps in the solver will be:         6000

[scc@head:~/uwc-packages]$ squeue -j 126 -o "%.8i %.10T %.12M %.12l %.12L"
   JOBID      STATE         TIME   TIME_LIMIT    TIME_LEFT
     126    RUNNING      2:03:38      6:00:00      3:56:22

[scc@head:~/uwc-packages]$ ^C

[scc@head:~/uwc-packages]$ sstat -a -j 126 \
  --format=JobID,AveCPU,AveRSS,MaxRSS,MaxRSSTask
JobID            AveCPU     AveRSS     MaxRSS MaxRSSTask
------------ ---------- ---------- ---------- ----------
sstat: error: No steps running for JobId=126
Yes, the heavy benchmark appears to have completed successfully at 06:08. All 6000 timestamp files (at the configured reporting intervals) have been accounted for through the final step, the seismograms have been generated, and the runner has written result.json and timing.json.

SPECFEM3D — Heavy benchmark
6000 / 6000 steps reached
Approximate total runtime
29 min
Seismogram file
380 KB
Started
05:39
Finished
06:08
1. Numerical stability check
The maximum suggested timestep matches the expected value.

Parameter

Value

Maximum suggested DT

0.0036 s

Actual prescribed DT

0.00275 s

Percentage of stability limit

76.39%

Margin below limit

23.61%

Timestep criterion

Passed

Actual timestep
Stability limit
0 s

0.0036 s

2. Final validation
Run these in your second SSH terminal:

tail -n 40 "$HEAVY/OUTPUT_FILES/output_solver.txt"

Get the exact execution times:

cat "$HEAVY/timing.json"

Verify the benchmark configuration:

specfem-orkney verify "$HEAVY"

Inspect the recorded results:

cat "$HEAVY/result.json"

Confirm all Slurm steps exited successfully and retrieve peak memory usage:

sacct -j 126 \
  --format=JobID,JobName%22,State,Elapsed,ExitCode,MaxRSS

The sstat error you received is expected because there are no longer any active job steps. It is not a benchmark failure.

3. Overall competition progress
Baseline simulation

Completed and verified
2%

Scientific visualisation

MP4 generated
4%

Heavy simulation

Completed; final verification pending
4%

Computational tasks completed by competition weighting
10 / 10 percentage points
Subject to validation and official judging
4. Remaining tasks
Submission checklist

0/8

Verify heavy benchmark outputs

Inspect the MP4 visually

Obtain organiser approval for the HDF5 patch

Demonstrate the animation to an organiser

Document the Mesa rendering workaround

Assemble submission directory

Review all submission files

Submit benchmark
We are nearly eight hours ahead of your 14:00 target.

Once we confirm the heavy solver's final output and exit codes, we can release the Slurm allocation so your teammates can use all three nodes.

Do not rerun or optimise anything yet. First preserve and validate the successful results. The outstanding eligibility issue remains organiser approval of the HDF5 patch.

Can kieran run his benchmark now?
Yes. Your heavy benchmark has finished executing, but Slurm job 126 is still exclusively reserving all three nodes. You need to release them first.

1. Confirm successful completion
In your second SSH terminal:

sacct -j 126 --format=JobID,JobName%22,State,Elapsed,ExitCode

specfem-orkney verify "$HEAVY"

Confirm that all benchmark steps show COMPLETED with exit code 0:0.

2. Release the cluster
Go to your original tmux terminal, where you started the Slurm allocation, and run:

exit

This releases the salloc allocation.

Alternatively, from your second SSH terminal:

scancel 126

You only need to use one of these methods.

3. Confirm the nodes are available
squeue
sinfo -N -l

All three nodes should show idle, unless another job has already started.

Kieran can then submit his benchmark.

Releasing the allocation will not delete your results, binaries, MP4, databases or Nix packages. You can continue validating and preparing your submission while Kieran runs his benchmark, provided you avoid resource-intensive processing on the head node.


1 selection
Let's check all the boxes together
Let's work through each task in order and only mark it complete once we have sufficient evidence. We can do most of this without occupying the compute nodes, allowing Kieran to run his benchmarks.

SPECFEM3D submission checklist
0/8 completed

Verify heavy benchmark outputs

Inspect the MP4 visually

Obtain organiser approval for the HDF5 patch

Demonstrate the animation to an organiser

Document the Mesa rendering workaround

Assemble submission directory

Review all submission files

Submit benchmark
Task 1 — Verify heavy benchmark outputs
Open your second SSH terminal. We will first establish the exact paths so that we don't accidentally inspect the wrong run.

export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"

BASE="$UWC_NIX_WORK/results/specfem3d/baseline-20261208-041457"

HEAVY="$UWC_NIX_WORK/results/specfem3d/heavy-20261208-053922"

1.1 Verify the benchmark configuration
specfem-orkney verify "$BASE"
specfem-orkney verify "$HEAVY"

1.2 Confirm the heavy solver finished correctly
tail -n 40 "$HEAVY/OUTPUT_FILES/output_solver.txt"

1.3 Retrieve the exact benchmark timings
echo "=== BASELINE ==="
cat "$BASE/timing.json"

echo "=== HEAVY ==="
cat "$HEAVY/timing.json"

1.4 Inspect the recorded scientific results
cat "$HEAVY/result.json"

1.5 Confirm Slurm exit codes
sacct -j 126 \
  --format=JobID,JobName%22,State,Elapsed,ExitCode,MaxRSS

1.6 Check the required output files
ls -lh \
  "$BASE/OUTPUT_FILES/seismograms.h5" \
  "$HEAVY/OUTPUT_FILES/seismograms.h5" \
  "$BASE/movie/orkney-surface.mp4"

Acceptance criteria
Requirement

Status

Baseline completed 7700 steps

Passed

Baseline input verification

Passed

Heavy reached step 6000

Passed

Heavy timestep stability criterion

Passed

Heavy input verification

Awaiting confirmation

Heavy solver finalisation

Awaiting confirmation

Scientific output validation

Awaiting confirmation

Heavy Slurm exit codes

Awaiting confirmation

MP4 generated

Passed

All the commands above are read-only and will not interfere with Kieran's benchmark.

Send me the complete output of these commands. We'll verify the results, tick the first box and move directly to Task 2.

We will not promote or officially submit the results until we have resolved the outstanding organiser approval for the HDF5 patch.

[scc@head:~/uwc-packages]$ export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

export UWC_NIX_WORK="$HOME/uwc-nix-work"
export UWC_BEST="$UWC_NIX_WORK/BEST"

BASE="$UWC_NIX_WORK/results/specfem3d/baseline-20261208-041457"

HEAVY="$UWC_NIX_WORK/results/specfem3d/heavy-20261208-053922"

[scc@head:~/uwc-packages]$ specfem-orkney verify "$BASE"
specfem-orkney verify "$HEAVY"
verify ok: NPROC = 48
verify ok: NPROC = 48

[scc@head:~/uwc-packages]$ tail -n 40 "$HEAVY/OUTPUT_FILES/output_solver.txt"
 Time steps remaining =          100
 Estimated remaining time in seconds =    25.8707695
 Estimated remaining time in hh:mm:ss =      0 h 00 m 25 s
 Estimated total run time in seconds =    1552.24622
 Estimated total run time in hh:mm:ss =      0 h 25 m 52 s
 We have done    98.3333359     % of that
 The run will finish approximately on (in local time): Tue Dec 08, 2026 06:07

 Time step #         6000
 Time:    13.8972502      seconds
 Elapsed time in seconds =    1552.2438562030000
 Elapsed time in hh:mm:ss =      0 h 25 m 52 s
 Mean elapsed time per time step in seconds =   0.258707315
 Max norm displacement vector U in all slices (m) =    14.3379450
 Time steps done =         6000  out of         6000
 Time steps remaining =            0
 Estimated remaining time in seconds =    0.00000000
 Estimated remaining time in hh:mm:ss =      0 h 00 m 00 s
 Estimated total run time in seconds =    1552.24390
 Estimated total run time in hh:mm:ss =      0 h 25 m 52 s
 We have done    100.000000     % of that

 Writing the seismograms
 Component: .semd
 Total number of receivers collected is            5  out of            5
 Creating seismograms in HDF5 file format
   writing waveforms by main...
   seismogram file: ./OUTPUT_FILES/seismograms.h5
 Total number of time steps written:         6000
 Writing the seismograms by main proc alone took    1.17009208E-02  seconds

 Time loop finished. Timing info:
 Total elapsed time in seconds =    1552.4974479969999
 Total elapsed time in hh:mm:ss =      0 h 25 m 52 s

 finalizing simulation


 End of the simulation


[scc@head:~/uwc-packages]$ echo "=== BASELINE ==="
cat "$BASE/timing.json"

echo "=== HEAVY ==="
cat "$HEAVY/timing.json"
=== BASELINE ===
{
  "mesher": 104.766,
  "databases": 13.306,
  "solver": 502.745
}
=== HEAVY ===
{
  "mesher": 8.211,
  "databases": 145.656,
  "solver": 1566.375
}

[scc@head:~/uwc-packages]$ cat "$HEAVY/result.json"
{
  "bench": "specfem3d",
  "case": "heavy",
  "toolchain": "gnu",
  "run_id": "heavy-20261208-053922",
  "host": "head",
  "time": "2026-12-08T06:08:02+0200",
  "metrics": {
    "solver_s": 1566.375,
    "mesher_s": 8.211,
    "databases_s": 145.656,
    "total_s": 1720.242,
    "nstep": 6000.0,
    "ranks": 48.0,
    "dt_max_suggested": 0.00359999994
  },
  "valid": "yes",
  "note": "",
  "packages": [
    "/nix/store/3xmw5mgq4ijy9hsywr6g34rsbprpfgpw-specfem3d-orkney-4.1.1"
  ],
  "files": [
    "DATA/CMTSOLUTION",
    "DATA/Par_file",
    "DATA/STATIONS",
    "DATA/STATIONS_FILTERED",
    "DATA/meshfem3D_files/Mesh_Par_file",
    "DATA/meshfem3D_files/flat1.dat",
    "DATA/meshfem3D_files/flat2.dat",
    "DATA/meshfem3D_files/flat3.dat",
    "DATA/meshfem3D_files/flat4.dat",
    "DATA/meshfem3D_files/flat5.dat",
    "DATA/meshfem3D_files/interfaces.dat",
    "DATABASES_MPI/Database.h5",
    "DATABASES_MPI/external_mesh.h5",
    "DATA_baseline/CMTSOLUTION",
    "DATA_baseline/Par_file",
    "DATA_baseline/STATIONS",
    "DATA_baseline/meshfem3D_files/Mesh_Par_file",
    "DATA_baseline/meshfem3D_files/flat1.dat",
    "DATA_baseline/meshfem3D_files/flat2.dat",
    "DATA_baseline/meshfem3D_files/flat3.dat",
    "DATA_baseline/meshfem3D_files/flat4.dat",
    "DATA_baseline/meshfem3D_files/flat5.dat",
    "DATA_baseline/meshfem3D_files/interfaces.dat",
    "OUTPUT_FILES/mesh_quality_histogram.txt",
    "OUTPUT_FILES/output_generate_databases.txt",
    "OUTPUT_FILES/output_list_sources.txt",
    "OUTPUT_FILES/output_list_stations.txt",
    "OUTPUT_FILES/output_meshfem3D.txt",
    "OUTPUT_FILES/output_solver.txt",
    "OUTPUT_FILES/plot_mesh_quality_histogram.gnu",
    "OUTPUT_FILES/plot_source_time_function.txt",
    "OUTPUT_FILES/seismograms.h5",
    "OUTPUT_FILES/sr.vtk",
    "OUTPUT_FILES/starttimeloop.txt",
    "OUTPUT_FILES/surface_from_mesher.h",
    "OUTPUT_FILES/timestamp000005",
    "OUTPUT_FILES/timestamp000100",
    "OUTPUT_FILES/timestamp000200",
    "OUTPUT_FILES/timestamp000300",
    "OUTPUT_FILES/timestamp000400",
    "OUTPUT_FILES/timestamp000500",
    "OUTPUT_FILES/timestamp000600",
    "OUTPUT_FILES/timestamp000700",
    "OUTPUT_FILES/timestamp000800",
    "OUTPUT_FILES/timestamp000900",
    "OUTPUT_FILES/timestamp001000",
    "OUTPUT_FILES/timestamp001100",
    "OUTPUT_FILES/timestamp001200",
    "OUTPUT_FILES/timestamp001300",
    "OUTPUT_FILES/timestamp001400",
    "OUTPUT_FILES/timestamp001500",
    "OUTPUT_FILES/timestamp001600",
    "OUTPUT_FILES/timestamp001700",
    "OUTPUT_FILES/timestamp001800",
    "OUTPUT_FILES/timestamp001900",
    "OUTPUT_FILES/timestamp002000",
    "OUTPUT_FILES/timestamp002100",
    "OUTPUT_FILES/timestamp002200",
    "OUTPUT_FILES/timestamp002300",
    "OUTPUT_FILES/timestamp002400",
    "OUTPUT_FILES/timestamp002500",
    "OUTPUT_FILES/timestamp002600",
    "OUTPUT_FILES/timestamp002700",
    "OUTPUT_FILES/timestamp002800",
    "OUTPUT_FILES/timestamp002900",
    "OUTPUT_FILES/timestamp003000",
    "OUTPUT_FILES/timestamp003100",
    "OUTPUT_FILES/timestamp003200",
    "OUTPUT_FILES/timestamp003300",
    "OUTPUT_FILES/timestamp003400",
    "OUTPUT_FILES/timestamp003500",
    "OUTPUT_FILES/timestamp003600",
    "OUTPUT_FILES/timestamp003700",
    "OUTPUT_FILES/timestamp003800",
    "OUTPUT_FILES/timestamp003900",
    "OUTPUT_FILES/timestamp004000",
    "OUTPUT_FILES/timestamp004100",
    "OUTPUT_FILES/timestamp004200",
    "OUTPUT_FILES/timestamp004300",
    "OUTPUT_FILES/timestamp004400",
    "OUTPUT_FILES/timestamp004500",
    "OUTPUT_FILES/timestamp004600",
    "OUTPUT_FILES/timestamp004700",
    "OUTPUT_FILES/timestamp004800",
    "OUTPUT_FILES/timestamp004900",
    "OUTPUT_FILES/timestamp005000",
    "OUTPUT_FILES/timestamp005100",
    "OUTPUT_FILES/timestamp005200",
    "OUTPUT_FILES/timestamp005300",
    "OUTPUT_FILES/timestamp005400",
    "OUTPUT_FILES/timestamp005500",
    "OUTPUT_FILES/timestamp005600",
    "OUTPUT_FILES/timestamp005700",
    "OUTPUT_FILES/timestamp005800",
    "OUTPUT_FILES/timestamp005900",
    "OUTPUT_FILES/timestamp006000",
    "OUTPUT_FILES/values_from_mesher.h",
    "bin/xgenerate_databases",
    "bin/xmeshfem3D",
    "bin/xspecfem3D",
    "commands.txt",
    "databases.stderr",
    "databases.stdout",
    "mesher.stderr",
    "mesher.stdout",
    "orkney_map_clean.png",
    "run.json",
    "scripts/0001-fix-hdf5-integer-attribute.patch",
    "scripts/ORKNEY-PATCH-NOTE.md",
    "scripts/build-specfem3d.sh",
    "scripts/effective-Makefile",
    "solver.stderr",
    "solver.stdout",
    "timing.json"
  ]
}

[scc@head:~/uwc-packages]$ sacct -j 126 \
  --format=JobID,JobName%22,State,Elapsed,ExitCode,MaxRSS
JobID                       JobName      State    Elapsed ExitCode     MaxRSS
------------ ---------------------- ---------- ---------- -------- ----------
126                specfem-baseline  COMPLETED   02:06:55      0:0
126.0                      hostname  COMPLETED   00:00:00      0:0       768K
126.1                    xmeshfem3D  COMPLETED   00:01:45      0:0     60116K
126.2           xgenerate_databases  COMPLETED   00:00:13      0:0   1461784K
126.3                    xspecfem3D  COMPLETED   00:08:23      0:0    220772K
126.4                    xmeshfem3D  COMPLETED   00:00:08      0:0    196292K
126.5           xgenerate_databases  COMPLETED   00:02:26      0:0   5552520K
126.6                    xspecfem3D  COMPLETED   00:26:06      0:0   1486364K

[scc@head:~/uwc-packages]$
Task 1 passed. Both the baseline and heavy benchmarks have completed successfully, with all Slurm steps returning exit code 0:0. The automated runner also reports "valid": "yes" for the heavy run.

Final benchmark results
Metric

Baseline

Heavy

MPI ranks

48

48

Nodes

3

3

Time steps completed

7700

6000

Mesh generation

104.766 s

8.211 s

Database generation

13.306 s

145.656 s

Solver runtime

502.745 s

1566.375 s

Total runtime

620.817 s

1720.242 s

Receivers collected

5/5

5/5

Input verification

Passed

Passed

Slurm exit codes

Passed

Passed

Solver performance

Baseline
8m 22.745s

Heavy
26m 6.375s

The heavy solver took 3.12 times as long as the baseline solver.
The heavy solver runtime of 1566.375 seconds is the performance figure we should preserve for submission, alongside the internal simulation timer of 1552.497 seconds.

The patch and patch disclosure are also present in the recorded files. Official eligibility still requires organiser approval.

Updated checklist
Submission progress

1/8 completed

Verify heavy benchmark outputs

Inspect the MP4 visually

Obtain organiser approval for the HDF5 patch

Demonstrate the animation to an organiser

Document the Mesa rendering workaround

Assemble submission directory

Review all submission files

Submit benchmark
Task 2 — Inspect the MP4 visually
On your local WSL terminal, not the cluster, run:

scp scc@100.72.53.58:/home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/movie/orkney-surface.mp4 /mnt/c/Users/Mcpet/Downloads/

Then open the video:

explorer.exe 'C:\Users\Mcpet\Downloads\orkney-surface.mp4'

Check the following:


Video plays from beginning to end

Orkney geographical map is visible

All five seismic stations are marked

Earthquake source location is marked

Seismic waves visibly propagate across the surface

Amplitude colour scale is visible

No missing frames or rendering artefacts
If you have already watched the video, send me a screenshot of a frame during playback so we can inspect the visualisation together.

After that, we can prepare the patch approval request and document the rendering workaround.

All checks are successful
Task 2 passed. Both simulations have been verified, and the MP4 has passed your visual inspection.

Submission progress

2/8 completed

Verify heavy benchmark outputs

Inspect the MP4 visually

Obtain organiser approval for the HDF5 patch

Demonstrate the animation to an organiser

Document the Mesa rendering workaround

Assemble submission directory

Review all submission files

Submit benchmark
Task 3 — Obtain organiser approval
When the organisers arrive, explain the HDF5 issue using the following:

We encountered an HDF5 compatibility issue in SPECFEM3D Cartesian v4.1.1. The original code incorrectly resizes a native integer datatype using the length of the attribute name, causing HDF5 1.14.6 to reject the operation.

We applied an existing upstream SPECFEM3D fix, commit 4f8b2995c71664920995b000e00b7e1ef3f6c161, which removes the incorrect datatype resizing operation.

The patch does not modify the prescribed benchmark inputs or numerical algorithms. Both simulations completed successfully using 48 MPI ranks, and all automated verification checks passed.

We have included the patch, technical explanation and build recipe in our recorded results.

Could you confirm whether this patch is permitted and whether our completed runs are eligible for scoring?

Supporting evidence
Have these files ready to show the organiser:

cat "$HEAVY/scripts/ORKNEY-PATCH-NOTE.md"

cat "$HEAVY/scripts/0001-fix-hdf5-integer-attribute.patch"

Task 4 — Demonstrate the animation
While speaking to the organiser, play the MP4 on your laptop and demonstrate the geographical map, seismic stations, earthquake source and propagating waves.

Make sure they acknowledge the demonstration for scoring purposes.

Are the organisers available yet? If not, we can temporarily skip tasks 3 and 4 and proceed with documenting the Mesa rendering workaround and preparing the submission.


1 selection
Our mentor just said I don't need to bring it up with the organisers, he said it was just something he made note of.
He just said to add a readme to mention it and add the patch file in the submssion


I noticed the repo specifies that it wants


A README.md file documenting your compilers, MPI implementation, HDF5 version, build process, compiler flags, Par_file / Mesh_Par_file decomposition parameters, and exact mpirun commands.
Your build and compilation scripts, along with your compiled binaries (xmeshfem3D, xgenerate_databases, xspecfem3D).
Baseline run outputs: seismograms.h5 and output_*.txt.
An .mp4 animation recording of your Stage 2 ParaView surface visualisation.
Heavy run outputs: seismograms.h5 and output_*.txt.

pride@DESKTOP-211UNDE:/mnt/c/Users/Mcpet$ sudo netbird up --setup-key D1763664-3B62-41BA-B706-0B4FDF4E9AB1
[sudo: authenticate] Password:
Error: daemon up failed: login failed: rpc error: code = PermissionDenied desc = couldn't add peer: setup key is invalid
pride@DESKTOP-211UNDE:/mnt/c/Users/Mcpet$ ssh scc@100.72.53.58
Last login: Tue Dec  8 10:02:58 2026 from 100.72.155.161

[scc@head:~]$ ls
BEST  gcroots  io500-run  jargon-cluster  step2.sh  uwc-extra  uwc-gcroots  uwc-nix-work  uwc-packages

[scc@head:~]$ cd uwc-nix-work/

[scc@head:~/uwc-nix-work]$ ls
BEST      provenance    slurm-76.out  slurm-83.out  submission        uwc-hpcg-101.err  uwc-hpcg-72.out  uwc-hpcg-93.err  uwc-hpcg-94.out  uwc-hpcg-99.err
hpl-test  results       slurm-77.out  slurm-88.out  uwc-hpcg-100.err  uwc-hpcg-101.out  uwc-hpcg-89.err  uwc-hpcg-93.out  uwc-hpcg-95.err  uwc-hpcg-99.out
logs      slurm-75.out  slurm-80.out  slurm-92.out  uwc-hpcg-100.out  uwc-hpcg-72.err   uwc-hpcg-89.out  uwc-hpcg-94.err  uwc-hpcg-95.out

[scc@head:~/uwc-nix-work]$ ls submission/
ecsim  hpcg  hpl  io500

[scc@head:~/uwc-nix-work]$ ls results/
ecsim             hpcg-score-intel-prebuilt-1  hpl-score-gnu-1            hpl-score-gnu-3.slurm.out  hpl-three-node-driver-80  RESULTS.md
hpcg-72           hpcg-three-node-89           hpl-score-gnu-2            hpl-three-node-88          hpl-three-node-driver-83  specfem3d
hpcg-score-gnu-1  hpcg-three-node-driver-89    hpl-score-gnu-2.slurm.out  hpl-three-node-driver-76   hpl-three-node-driver-88
hpcg-score-gnu-2  hpl-75                       hpl-score-gnu-3            hpl-three-node-driver-77   RESULTS.csv

[scc@head:~/uwc-nix-work]$ cd results/

[scc@head:~/uwc-nix-work/results]$ cd specfem3d/

[scc@head:~/uwc-nix-work/results/specfem3d]$ ls
baseline-20261208-041457  heavy-20261208-053922

[scc@head:~/uwc-nix-work/results/specfem3d]$ cd baseline-20261208-041457/

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ cd ..

[scc@head:~/uwc-nix-work/results/specfem3d]$ ls baseline-20261208-041457/
bin           DATA           DATABASES_MPI     databases.stdout  mesher.stdout  orkney_map_clean.png  result.json  scripts        solver.stdout
commands.txt  DATA_baseline  databases.stderr  mesher.stderr     movie          OUTPUT_FILES          run.json     solver.stderr  timing.json

[scc@head:~/uwc-nix-work/results/specfem3d]$

[scc@head:~/uwc-nix-work/results/specfem3d]$ ls heavy-20261208-053922/
bin           DATA           DATABASES_MPI     databases.stdout  mesher.stdout         OUTPUT_FILES  run.json  solver.stderr  timing.json
commands.txt  DATA_baseline  databases.stderr  mesher.stderr     orkney_map_clean.png  result.json   scripts   solver.stdout

[scc@head:~/uwc-nix-work/results/specfem3d]$ ls OUTPUT
ls: cannot access 'OUTPUT': No such file or directory

[scc@head:~/uwc-nix-work/results/specfem3d]$ cd baseline-20261208-041457/

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ ls OUTPUT_FILES/
mesh_quality_histogram.txt       shakemap.h5            timestamp000600  timestamp001700  timestamp002800  timestamp003900  timestamp005000  timestamp006100  timestamp007200
movie_surface.h5                 shakemap.xmf           timestamp000700  timestamp001800  timestamp002900  timestamp004000  timestamp005100  timestamp006200  timestamp007300
movie_surface.xmf                sr.vtk                 timestamp000800  timestamp001900  timestamp003000  timestamp004100  timestamp005200  timestamp006300  timestamp007400
output_generate_databases.txt    starttimeloop.txt      timestamp000900  timestamp002000  timestamp003100  timestamp004200  timestamp005300  timestamp006400  timestamp007500
output_list_sources.txt          surface_from_mesher.h  timestamp001000  timestamp002100  timestamp003200  timestamp004300  timestamp005400  timestamp006500  timestamp007600
output_list_stations.txt         timestamp000005        timestamp001100  timestamp002200  timestamp003300  timestamp004400  timestamp005500  timestamp006600  timestamp007700
output_meshfem3D.txt             timestamp000100        timestamp001200  timestamp002300  timestamp003400  timestamp004500  timestamp005600  timestamp006700  values_from_mesher.h
output_solver.txt                timestamp000200        timestamp001300  timestamp002400  timestamp003500  timestamp004600  timestamp005700  timestamp006800
plot_mesh_quality_histogram.gnu  timestamp000300        timestamp001400  timestamp002500  timestamp003600  timestamp004700  timestamp005800  timestamp006900
plot_source_time_function.txt    timestamp000400        timestamp001500  timestamp002600  timestamp003700  timestamp004800  timestamp005900  timestamp007000
seismograms.h5                   timestamp000500        timestamp001600  timestamp002700  timestamp003800  timestamp004900  timestamp006000  timestamp007100

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$
 There's certain files I'm not seeing, the readme which we'll create next,  idk what Par_file / Mesh_Par_file  are


I think I see the command

I'm not gonna list all the files I can't see, let's just cross reference so ik where/what each file is

Based on your directory listings and the earlier result.json, we already have almost everything required for the SPECFEM3D submission. Most of the files you cannot see are simply inside subdirectories.

The README still needs to be created, and the submission files need to be assembled under ~/uwc-nix-work/submission/specfem3d/.

Regarding the HDF5 patch, we'll follow your mentor's guidance by documenting it in the README and including the patch file. Separate organiser approval has not been obtained, but your mentor has advised that it is unnecessary.

1. Cross-reference the submission requirements
Required file or information

Current location

Status

README.md

Not created yet

Pending

Compiler versions

Build provenance

Extract

MPI implementation and version

Build provenance

Extract

HDF5 version

Build provenance

Extract

Compiler flags

scripts/effective-Makefile

Present

Build process

scripts/build-specfem3d.sh

Present

Par_file

DATA/Par_file

Present

Mesh_Par_file

DATA/meshfem3D_files/Mesh_Par_file

Present

Exact execution commands

commands.txt

Present

xmeshfem3D

bin/xmeshfem3D

Present

xgenerate_databases

bin/xgenerate_databases

Present

xspecfem3D

bin/xspecfem3D

Present

Baseline seismograms

Baseline OUTPUT_FILES/seismograms.h5

Present

Baseline output logs

Baseline OUTPUT_FILES/output_*.txt

Present

MP4 animation

Baseline movie/orkney-surface.mp4

Present

Heavy seismograms

Heavy OUTPUT_FILES/seismograms.h5

Present

Heavy output logs

Heavy OUTPUT_FILES/output_*.txt

Present

HDF5 patch

scripts/0001-fix-hdf5-integer-attribute.patch

Present

Patch explanation

scripts/ORKNEY-PATCH-NOTE.md

Present

2. What are Par_file and Mesh_Par_file?
These are the two main configuration files controlling the simulation.

Par_file

DATA/Par_file
Controls how the earthquake simulation is executed.

Number of MPI processes (NPROC)

Number of time steps (NSTEP)

Time step size (DT)

Movie generation

Shakemap generation

Mesh_Par_file

DATA/meshfem3D_files/Mesh_Par_file
Controls how the physical geographical domain is discretised and divided between MPI processes.

Horizontal mesh resolution

MPI decomposition

Vertical mesh regions

Mesh geometry

Our expected configuration
Parameter

Baseline

Heavy

NPROC

48

48

NPROC_XI

6

6

NPROC_ETA

8

8

NEX_XI

144

288

NEX_ETA

96

192

NSTEP

7700

6000

DT

0.0055

0.00275

MOVIE_SURFACE

True

False

CREATE_SHAKEMAP

True

False

What does the 6 × 8 decomposition mean?

16 ranks
16 ranks
16 ranks
Illustrative domain decomposition. Actual rank-to-node mapping may differ.
The geographical domain is divided into 48 partitions:

N
P
R
O
C
=
N
P
R
O
C
X
I
×
N
P
R
O
C
E
T
A
NPROC=NPROC 
XI
​
 ×NPROC 
ETA
​
 
48
=
6
×
8
48=6×8
Each MPI rank is responsible for a portion of the simulation domain and communicates with neighbouring ranks as the seismic waves propagate.

3. What the final submission should look like
I suggest the following directory structure to make it easy for the judges to navigate.

 submission/specfem3d/

README.md

bin/

xmeshfem3D

xgenerate_databases

xspecfem3D

scripts/

build-specfem3d.sh

effective-Makefile

0001-fix-hdf5-integer-attribute.patch

ORKNEY-PATCH-NOTE.md

baseline/

DATA/Par_file

DATA/meshfem3D_files/Mesh_Par_file

OUTPUT_FILES/seismograms.h5

OUTPUT_FILES/output_*.txt

commands.txt

timing.json

result.json

heavy/

DATA/Par_file

DATA/meshfem3D_files/Mesh_Par_file

OUTPUT_FILES/seismograms.h5

OUTPUT_FILES/output_*.txt

commands.txt

timing.json

result.json

visualisation/

orkney-surface.mp4

provenance/

slurm-accounting.txt

software-versions.txt

rendering-workaround.md

This is a proposed structure, not a directory that has already been created. We should also retain the complete input directories for reproducibility.

4. Let's inspect the files before writing the README
Run the following on the cluster head node. These are all read-only commands.

Step A — Establish the paths
BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

HEAVY="$HOME/uwc-nix-work/results/specfem3d/heavy-20261208-053922"

Step B — Locate the configuration files
ls -lh "$BASE/DATA/Par_file"
ls -lh "$BASE/DATA/meshfem3D_files/Mesh_Par_file"

ls -lh "$HEAVY/DATA/Par_file"
ls -lh "$HEAVY/DATA/meshfem3D_files/Mesh_Par_file"

Step C — Extract the actual simulation parameters
for RUN in "$BASE" "$HEAVY"; do
    echo "=== $(basename "$RUN") ==="

    grep -E '^[[:space:]]*(NPROC|NSTEP|DT|MOVIE_SURFACE|CREATE_SHAKEMAP)[[:space:]]*=' \
        "$RUN/DATA/Par_file"

    grep -E '^[[:space:]]*(NPROC_XI|NPROC_ETA|NEX_XI|NEX_ETA|NREGIONS)[[:space:]]*=' \
        "$RUN/DATA/meshfem3D_files/Mesh_Par_file"
done

Step D — Inspect the exact execution commands
echo "=== BASELINE ==="
cat "$BASE/commands.txt"

echo "=== HEAVY ==="
cat "$HEAVY/commands.txt"

An important distinction here: we used GNU Open MPI with Slurm's srun launcher rather than directly invoking mpirun. The README must document what we actually executed, not invent equivalent commands and claim we used them.

Step E — Inspect the compilation files
ls -lh "$BASE/bin/"
ls -lh "$BASE/scripts/"

cat "$BASE/scripts/build-specfem3d.sh"

Step F — Identify the software versions and dependencies
ldd "$BASE/bin/xspecfem3D"

grep -iE 'gfortran|gcc|mpif|hdf5|FCFLAGS|CFLAGS|FFLAGS|march|mtune' \
    "$BASE/scripts/effective-Makefile"

Because we used Nix, we should extract the versions associated with the actual compiled binary rather than whatever compiler happens to be available in the current terminal.

5. Updated submission checklist
Submission progress

3/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround

Create README.md

Assemble submission directory

Review all submission files

Submit benchmark
Send me the outputs from Steps B–F. We can then write a technically accurate README covering every requirement, including the software version justification, Nix build process, HDF5 patch, Mesa workaround and measured benchmark performance.

There is no need to rerun either simulation.

Also, the NetBird setup key appeared in your pasted terminal output. Although it was rejected as invalid, avoid including it in any submission logs or documentation.

Here are the outputs


[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

HEAVY="$HOME/uwc-nix-work/results/specfem3d/heavy-20261208-053922"

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ ls -lh "$BASE/DATA/Par_file"
ls -lh "$BASE/DATA/meshfem3D_files/Mesh_Par_file"

ls -lh "$HEAVY/DATA/Par_file"
ls -lh "$HEAVY/DATA/meshfem3D_files/Mesh_Par_file"
-rw-r--r-- 1 scc scc 18K Dec  8 04:25 /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/DATA/Par_file
-rw-r--r-- 1 scc scc 3.8K Dec  8 04:25 /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/DATA/meshfem3D_files/Mesh_Par_file
-rw-r--r-- 1 scc scc 18K Dec  8 05:39 /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/DATA/Par_file
-rw-r--r-- 1 scc scc 3.8K Dec  8 05:39 /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/DATA/meshfem3D_files/Mesh_Par_file

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ for RUN in "$BASE" "$HEAVY"; do
    echo "=== $(basename "$RUN") ==="

    grep -E '^[[:space:]]*(NPROC|NSTEP|DT|MOVIE_SURFACE|CREATE_SHAKEMAP)[[:space:]]*=' \
        "$RUN/DATA/Par_file"

    grep -E '^[[:space:]]*(NPROC_XI|NPROC_ETA|NEX_XI|NEX_ETA|NREGIONS)[[:space:]]*=' \
        "$RUN/DATA/meshfem3D_files/Mesh_Par_file"
done
=== baseline-20261208-041457 ===
NPROC                           = 48
NSTEP                           = 7700
DT                              = 0.0055
CREATE_SHAKEMAP                 = .true.
MOVIE_SURFACE                   = .true.
NEX_XI                          = 144
NEX_ETA                         = 96
NPROC_XI                        = 6
NPROC_ETA                       = 8
NREGIONS                        = 5
=== heavy-20261208-053922 ===
NPROC                           = 48
NSTEP                           = 6000
DT                              = 0.00275
CREATE_SHAKEMAP                 = .false.
MOVIE_SURFACE                   = .false.
NEX_XI                          = 288
NEX_ETA                         = 192
NPROC_XI                        = 6
NPROC_ETA                       = 8
NREGIONS                        = 5

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ echo "=== BASELINE ==="
cat "$BASE/commands.txt"

echo "=== HEAVY ==="
cat "$HEAVY/commands.txt"
=== BASELINE ===
cd /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457 && srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/bin/xmeshfem3D
cd /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457 && srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/bin/xgenerate_databases
cd /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457 && srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/bin/xspecfem3D
=== HEAVY ===
cd /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922 && srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/bin/xmeshfem3D
cd /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922 && srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/bin/xgenerate_databases
cd /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922 && srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/bin/xspecfem3D

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ ls -lh "$BASE/bin/"
ls -lh "$BASE/scripts/"

cat "$BASE/scripts/build-specfem3d.sh"
total 5.2M
-r-xr-xr-x 1 scc scc 1.4M Jan  1  1970 xgenerate_databases
-r-xr-xr-x 1 scc scc 840K Jan  1  1970 xmeshfem3D
-r-xr-xr-x 1 scc scc 3.0M Jan  1  1970 xspecfem3D
total 32K
-r--r--r-- 1 scc scc 1.2K Jan  1  1970 0001-fix-hdf5-integer-attribute.patch
-rw-r--r-- 1 scc scc  159 Dec  8 04:25 build-specfem3d.sh
-r--r--r-- 1 scc scc  18K Jan  1  1970 effective-Makefile
-r--r--r-- 1 scc scc  729 Jan  1  1970 ORKNEY-PATCH-NOTE.md
#!/usr/bin/env bash
# Run from the uwc-packages checkout; see the adjacent effective-Makefile.
nix build "git+file:$PWD#specfem3d" --no-link --print-out-paths

[scc@head:~/uwc-nix-work/results/specfem3d/baseline-20261208-041457]$ ldd "$BASE/bin/xspecfem3D"
        linux-vdso.so.1 (0x00007ad81a4ef000)
        libhdf5_hl.so.310 => /nix/store/18mf3a1zinlk9jakni9c6znaaryhbyby-hdf5-fortran-mpi-1.14.6/lib/libhdf5_hl.so.310 (0x00007ad81a4be000)
        libhdf5.so.310 => /nix/store/18mf3a1zinlk9jakni9c6znaaryhbyby-hdf5-fortran-mpi-1.14.6/lib/libhdf5.so.310 (0x00007ad819a00000)
        libhdf5_fortran.so.310 => /nix/store/18mf3a1zinlk9jakni9c6znaaryhbyby-hdf5-fortran-mpi-1.14.6/lib/libhdf5_fortran.so.310 (0x00007ad81a463000)
        libhdf5_hl_fortran.so.310 => /nix/store/18mf3a1zinlk9jakni9c6znaaryhbyby-hdf5-fortran-mpi-1.14.6/lib/libhdf5_hl_fortran.so.310 (0x00007ad81a43e000)
        libmpi_usempif08.so.40 => /nix/store/ffa7gycfcnpsbzywm2kxnq15kqhgdyrr-openmpi-5.0.11/lib/libmpi_usempif08.so.40 (0x00007ad81a3ee000)
        libmpi_usempi_ignore_tkr.so.40 => /nix/store/ffa7gycfcnpsbzywm2kxnq15kqhgdyrr-openmpi-5.0.11/lib/libmpi_usempi_ignore_tkr.so.40 (0x00007ad81a3dc000)
        libmpi_mpifh.so.40 => /nix/store/ffa7gycfcnpsbzywm2kxnq15kqhgdyrr-openmpi-5.0.11/lib/libmpi_mpifh.so.40 (0x00007ad81a363000)
        libmpi.so.40 => /nix/store/ffa7gycfcnpsbzywm2kxnq15kqhgdyrr-openmpi-5.0.11/lib/libmpi.so.40 (0x00007ad819600000)
        libgfortran.so.5 => /nix/store/yng56q2f751vxk8sdz1l0vr59rg4qa0q-gfortran-16.2.0-lib/lib/libgfortran.so.5 (0x00007ad819200000)
        libm.so.6 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/libm.so.6 (0x00007ad819edf000)
        libmvec.so.1 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/libmvec.so.1 (0x00007ad819105000)
        libgcc_s.so.1 => /nix/store/4xqn7w1bzyqq6sbdwsa2kq6718vj9f6g-gcc-16.2.0-lib/lib/libgcc_s.so.1 (0x00007ad81a333000)
        libc.so.6 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/libc.so.6 (0x00007ad818e00000)
        libdl.so.2 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/libdl.so.2 (0x00007ad81a32c000)
        libz.so.1 => /nix/store/chbc3fmijyvb0nb60llgvdd9x7m71lm3-zlib-1.4/lib/libz.so.1 (0x00007ad81a30c000)
        libsz.so.2 => /nix/store/6wsvl7pn281xsa41ylmj1mjhfs8fvyqk-libaec-1.1.8/lib/libsz.so.2 (0x00007ad81a2ff000)
        libaec.so.0 => /nix/store/6wsvl7pn281xsa41ylmj1mjhfs8fvyqk-libaec-1.1.8/lib/libaec.so.0 (0x00007ad81a2f3000)
        libhdf5_f90cstub.so.310 => /nix/store/18mf3a1zinlk9jakni9c6znaaryhbyby-hdf5-fortran-mpi-1.14.6/lib/../lib/libhdf5_f90cstub.so.310 (0x00007ad8199e0000)
        libhdf5_hl_f90cstub.so.310 => /nix/store/18mf3a1zinlk9jakni9c6znaaryhbyby-hdf5-fortran-mpi-1.14.6/lib/../lib/libhdf5_hl_f90cstub.so.310 (0x00007ad819ed5000)
        libucc.so.1 => /nix/store/vya8sdwb6g2v07bh33hszr4j99iq6s2v-ucc-1.9.0/lib/libucc.so.1 (0x00007ad8195b0000)
        libpthread.so.0 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/libpthread.so.0 (0x00007ad81a2ea000)
        libpsm2.so.2 => /nix/store/92rk7ayafvllw7yzas1mnv49471in1bi-libpsm2-12.0.1/lib/libpsm2.so.2 (0x00007ad819098000)
        libopen-pal.so.80 => /nix/store/ffa7gycfcnpsbzywm2kxnq15kqhgdyrr-openmpi-5.0.11/lib/libopen-pal.so.80 (0x00007ad818ca4000)
        libfabric.so.1 => /nix/store/crjdca663kh7cj9nwkzxy0jyzmxdyj6q-libfabric-2.7.0/lib/libfabric.so.1 (0x00007ad818200000)
        libucp.so.0 => /nix/store/1fylicmc4p8b3srqdp7avbxki6ygx9y6-ucx-1.23.2/lib/libucp.so.0 (0x00007ad81802a000)
        libucm.so.0 => /nix/store/1fylicmc4p8b3srqdp7avbxki6ygx9y6-ucx-1.23.2/lib/libucm.so.0 (0x00007ad81958f000)
        libucs.so.0 => /nix/store/1fylicmc4p8b3srqdp7avbxki6ygx9y6-ucx-1.23.2/lib/libucs.so.0 (0x00007ad817f86000)
        libuct.so.0 => /nix/store/1fylicmc4p8b3srqdp7avbxki6ygx9y6-ucx-1.23.2/lib/libuct.so.0 (0x00007ad819047000)
        libevent_core-2.1.so.7 => /nix/store/fcxzypsw2d71z6m9l7ajnfn6737c47pf-libevent-2.1.13/lib/libevent_core-2.1.so.7 (0x00007ad818c6a000)
        libevent_pthreads-2.1.so.7 => /nix/store/fcxzypsw2d71z6m9l7ajnfn6737c47pf-libevent-2.1.13/lib/libevent_pthreads-2.1.so.7 (0x00007ad819ece000)
        libhwloc.so.15 => /nix/store/cs11n5pj7aksfzclsv4r7pnga3krjpyn-hwloc-2.15.0-lib/lib/libhwloc.so.15 (0x00007ad817f19000)
        libpmix.so.2 => /nix/store/4sfa1s3nimviw21xc9l0l56z38msl3k8-pmix-5.0.11/lib/libpmix.so.2 (0x00007ad817c00000)
        libquadmath.so.0 => /nix/store/4xqn7w1bzyqq6sbdwsa2kq6718vj9f6g-gcc-16.2.0-lib/lib/libquadmath.so.0 (0x00007ad817ed0000)
        /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/ld-linux-x86-64.so.2 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib64/ld-linux-x86-64.so.2 (0x00007ad81a4f1000)
        librt.so.1 => /nix/store/754mnxiiif3q5jm5qvczm0a0d50bp9zf-glibc-2.44-57/lib/librt.so.1 (0x00007ad819ec7000)
        libnuma.so.1 => /nix/store/8j4ybva1c7l7lc23k6hhashdn8iclwps-numactl-2.0.18/lib/libnuma.so.1 (0x00007ad8199d1000)
        librdmacm.so.1 => /nix/store/xz3wgnj4zbvhr87hkbz4fdnkz15r25d6-rdma-core-65.0/lib/librdmacm.so.1 (0x00007ad81956b000)
        libefa.so.1 => /nix/store/xz3wgnj4zbvhr87hkbz4fdnkz15r25d6-rdma-core-65.0/lib/libefa.so.1 (0x00007ad819035000)
        libibverbs.so.1 => /nix/store/xz3wgnj4zbvhr87hkbz4fdnkz15r25d6-rdma-core-65.0/lib/libibverbs.so.1 (0x00007ad817ea9000)
        libuuid.so.1 => /nix/store/hxk9l0wf1addldw8pg6xp6xwx3mxlcz0-util-linux-minimal-2.42.4-lib/lib/libuuid.so.1 (0x00007ad81902b000)
        libbfd-2.46.so => /nix/store/v0wxy2kzzcricx8jzqdm7aml9zh2kagv-binutils-2.46-lib/lib/libbfd-2.46.so (0x00007ad817
We now have enough evidence to document almost all the technical requirements in the README. Your outputs confirm the software versions, compiler flags, spatial decomposition, execution commands and build scripts.

However, there is an important distinction when explaining why we chose 48 ranks: we chose 48 ranks primarily because of our available hardware, and then selected a 6 × 8 spatial decomposition to accommodate those ranks.

1. Why did we choose 48 MPI ranks?
Our cluster consists of three nodes, each containing 16 physical CPU cores.

Head


16 ranks
16 physical cores
Compute 1


16 ranks
16 physical cores
Compute 2


16 ranks
16 physical cores
48 MPI ranks
One MPI process per physical core
3
×
16
=
48
3×16=48
This allows us to utilise all physical CPU cores without placing multiple MPI processes on the same physical core.

Although the cluster has 96 logical CPUs through simultaneous multithreading, using 96 MPI ranks could introduce competition for execution units, cache and memory bandwidth.

That does not necessarily mean 96 ranks would be slower. We would need to benchmark both configurations to establish that.

What to tell the judges:

We selected 48 MPI ranks to utilise all 48 physical CPU cores across our three nodes. We assigned 16 ranks per node, with one CPU per task and core binding enabled, to reduce resource contention and provide predictable process placement.

2. Why a 6 × 8 spatial decomposition?
SPECFEM3D divides the simulation domain into smaller geographical regions. Each MPI rank is responsible for computing its own region.

The decomposition must satisfy:

N
P
R
O
C
=
N
P
R
O
C
X
I
×
N
P
R
O
C
E
T
A
NPROC=NPROC 
XI
​
 ×NPROC 
ETA
​
 
Therefore:

48
=
6
×
8
48=6×8

Example rank exchanging data with neighbouring ranks
Conceptual decomposition, not the actual MPI rank numbering or placement.
However, 6 × 8 is not the only possible decomposition for 48 ranks.

The decomposition also needs to divide the mesh resolution appropriately.

Decomposition

Baseline elements per rank (horizontal)

Heavy elements per rank (horizontal)

4 × 12

36 × 8

72 × 16

6 × 8 (ours)

24 × 12

48 × 24

8 × 6

18 × 16

36 × 32

12 × 4

12 × 24

24 × 48

16 × 3

9 × 32

18 × 64

These are arithmetically compatible decompositions; additional SPECFEM3D mesh constraints may apply.

Notice that every configuration has the same nominal number of horizontal elements per rank, but the shape of each partition changes.

How decomposition affects performance
A rank must communicate with neighbouring ranks along shared boundaries. Generally, compact partitions can reduce communication relative to the amount of computation performed.

Explore MPI decomposition
Baseline
Heavy
Spatial decomposition

4 × 12

6 × 8

8 × 6

12 × 4

16 × 3

MPI ranks
48
Horizontal partition dimensions
24 × 12
Horizontal elements per rank
288
Internal boundary length (element edges)
1488
Simplified horizontal mesh model. Boundary length is a communication proxy, not measured MPI traffic or runtime.
Interestingly, an 8 × 6 decomposition produces more square-shaped partitions in element-index space than our 6 × 8 configuration. It could potentially perform better, but we have not measured it.

Do not claim that 6 × 8 is mathematically optimal or experimentally the fastest.

What to tell the judges:

We used a 6 × 8 decomposition because it accommodates our 48 MPI ranks and divides both the baseline and heavy mesh resolutions evenly. It was also a previously tested configuration. We prioritised successful, reproducible benchmark completion before exploring alternative decompositions.

3. Why did we use GNU instead of Intel?
The main reason was availability, reliability and time management, rather than demonstrated superior performance.

When we started SPECFEM3D:

The GNU benchmark runner was already built and available on the cluster.

We confirmed that all three nodes could access it.

The GNU package included the HDF5 compatibility fix.

Open MPI was already integrated with Slurm through PMIx.

Building and validating another toolchain would have introduced additional competition-day risk.

Consideration

GNU

Intel

Compiler

GCC / GFortran

Intel oneAPI

MPI implementation

Open MPI

Intel MPI

Launcher

Slurm srun

Intel MPI Hydra

GNU runner availability confirmed

Yes

—

Full competition runs completed

Yes

Not tested

Actual performance comparison

Not established

Not established

Intel could potentially produce faster machine code through processor-specific optimisations, but that is not guaranteed.

What to tell the judges:

We chose GNU because the complete toolchain was already built, validated and integrated with our Nix and Slurm infrastructure. This reduced deployment risk and allowed us to prioritise completing both benchmark stages. Intel remained a possible optimisation path, but we did not establish that it would outperform GNU on this particular workload.

4. Confirmed software versions
Your ldd and effective-Makefile outputs provide the following evidence:

Software

Version

Purpose

SPECFEM3D Cartesian

4.1.1

Seismic simulation

GCC

16.2.0 runtime

C toolchain

GFortran

16.2.0 runtime

Fortran toolchain

Open MPI

5.0.11

Distributed parallel computation

Parallel HDF5

1.14.6

Scientific data storage

PMIx

5.0.11

MPI process management

UCX

1.23.2

Communication infrastructure

Libfabric

2.7.0

Communication infrastructure

ParaView

6.0.1

Scientific visualisation

Mesa

26.3.1

Software rendering

FFmpeg

9.0.2

Video encoding

The GCC and GFortran runtime versions are confirmed. We can additionally verify the compiler build versions through the Nix derivation before finalising the README.

Why these specific versions?
The primary justification is that these versions were provided by our Nix package environment, allowing us to maintain a consistent and reproducible software stack across the cluster.

We did not independently benchmark every available software version.

Component

Justification

SPECFEM3D 4.1.1

Prescribed by the competition

GCC and GFortran

Consistent GNU compilation toolchain

Open MPI

Existing Slurm integration and distributed execution support

HDF5

Parallel I/O and Fortran support required by SPECFEM3D

PMIx

Direct MPI process launching through Slurm

Mesa

CPU-based rendering without requiring a GPU

5. Understanding our compiler flags
Your effective Makefile confirms the following:

Flag

Purpose

-O2

Enables compiler optimisations to improve execution performance

-g

Generates debugging information

-I

Specifies additional include directories

-L

Specifies library search directories

-l

Links the required libraries

USE_HDF5

Enables HDF5-related code

-J./obj

Specifies the Fortran module output directory

Why -O2 instead of -O3?
-O2 enables substantial optimisation without some of the more aggressive transformations introduced by -O3.

Potential alternatives include:

Flag

Potential effect

-O0

No optimisation; useful for debugging

-O2

General performance optimisation

-O3

More aggressive loop and code optimisation

-march=native

Targets the build machine's CPU instruction capabilities

-march=graniterapids

Targets the Granite Rapids architecture

-ffast-math

Relaxes certain floating-point guarantees

We should not claim that we used -O3, architecture-specific optimisation or fast-math. None of those flags appear in the supplied active Makefile settings.

These are potential future optimisation experiments, subject to competition rules and numerical validation.

6. Understanding our execution command
This is the launcher we actually used:

srun --mpi=pmix \
     --nodes=3 \
     --ntasks=48 \
     --ntasks-per-node=16 \
     --cpus-per-task=1 \
     --cpu-bind=cores \
     --kill-on-bad-exit=1 \
     ./bin/xspecfem3D

Argument

Meaning

--mpi=pmix

Uses PMIx for MPI process management

--nodes=3

Distributes execution across three nodes

--ntasks=48

Launches 48 MPI processes

--ntasks-per-node=16

Places 16 processes on each node

--cpus-per-task=1

Allocates one Slurm CPU per process

--cpu-bind=cores

Binds processes to CPU cores

--kill-on-bad-exit=1

Terminates the job step if a process exits unsuccessfully

Why srun instead of mpirun?
Slurm already manages our cluster resources. Using srun with PMIx allows Slurm to launch the MPI processes directly, manage their placement and collect execution accounting.

We still use Open MPI for interprocess communication.

Slurm and MPI are not competing technologies. Slurm manages resources and execution, while MPI allows the distributed processes to communicate.

7. How did the heavy configuration affect performance?
Average computation time per simulation step
Baseline
64.68 ms

Heavy
258.71 ms

4.00×
Increase in computation time per step
This is particularly interesting because our horizontal mesh resolution increased by exactly four times:

288
×
192
144
×
96
=
4
144×96
288×192
​
 =4
And our measured time per step increased by approximately four times:

0.258707315
0.0646782145
≈
4.00
0.0646782145
0.258707315
​
 ≈4.00
The total solver runtime increased by only 3.12 times because the heavy benchmark requires fewer time steps.

This is a useful observation to present to the judges. However, it is not a formal parallel scaling experiment because we kept the number of MPI ranks constant, and other simulation parameters also changed.

8. Submission progress
Submission progress

3/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround

Create README.md

Assemble submission directory

Review all submission files

Submit benchmark
We now have the information needed to prepare the README, including the Mesa rendering workaround and HDF5 patch disclosure.

The remaining technical uncertainties are the exact compiler build provenance and whether alternative decompositions or Intel would improve performance. Neither prevents us from documenting our successful GNU runs accurately.

Video's Approved Let's move on to documenting the mesa rendering workaround
Task 4 complete — the visualisation has been approved.

Next, we need to document the Mesa rendering workaround so the judges understand the problem, how we diagnosed it, why we chose our solution and how it can be reproduced.

1. Mesa rendering workaround documentation
Create a file named rendering-workaround.md. We will include it in the submission's provenance directory and reference it in the main README.

SPECFEM3D — Headless ParaView Rendering Workaround
1. Problem encountered
Following the successful completion of the baseline SPECFEM3D simulation, we attempted to generate the required MP4 animation using the packaged ParaView visualisation workflow.

Although the simulation successfully produced the HDF5 and XDMF surface data, ParaView failed during rendering due to an unavailable OpenGL rendering backend.

The observed errors included:

Failure to initialise GLX.

Failure to initialise an EGL rendering device.

Unavailable OSMesa rendering support.

Segmentation fault (signal 11).

The issue affected visualisation only. It did not affect the SPECFEM3D simulation or its scientific outputs.

2. Root cause
The cluster head node operates in a headless environment. Although Xvfb provided a virtual X11 display, it did not independently provide a functional OpenGL rendering implementation.

The expected /run/opengl-driver/lib directory was unavailable, and the initial environment lacked an accessible Mesa software rendering driver.

Consequently, ParaView could not initialise the OpenGL context required to render the seismic surface animation.

3. Solution
We used Mesa's llvmpipe software renderer to perform OpenGL rendering on the CPU without requiring a dedicated GPU.

The following packages were introduced through a temporary Nix shell:

Mesa 26.3.1

libglvnd

mesa-demos 9.0.0

The environment was created using:

nix shell nixpkgs#mesa nixpkgs#libglvnd nixpkgs#mesa-demos -c bash
The Mesa rendering libraries were then explicitly exposed to the application:

export MESA=/nix/store/4pagimvxqnx65d4ac72jyvzmq56yjvzmq56yj3wy-mesa-26.3.1
The Mesa store path used during execution was:

export MESA=/nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1

export LD_LIBRARY_PATH="$MESA/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LIBGL_DRIVERS_PATH="$MESA/lib/dri"
export LIBGL_ALWAYS_SOFTWARE=1
export __GLX_VENDOR_LIBRARY_NAME=mesa
4. Validation
Before attempting the animation again, we independently validated the OpenGL rendering environment using glxinfo under Xvfb:

/nix/store/4lmv670mmhx1as224x99s52c6416xxic-xvfb-run-1+g87f6705/bin/xvfb-run \
    -a -s '-screen 0 1920x1080x24' glxinfo -B
The diagnostic confirmed:

Parameter	Result
Rendering implementation	Mesa
Renderer	llvmpipe
Mesa version	26.3.1
LLVM version	21.1.8
OpenGL version	4.6
Direct rendering	Enabled
Hardware acceleration	Disabled
This confirmed that a functional CPU-based OpenGL rendering context was available.

5. Animation generation
After validating the rendering environment, the original packaged visualisation workflow was executed again:

export PATH="$HOME/gcroots/specfem-orkney-gnu/bin:$HOME/gcroots/scc-results/bin:$PATH"

BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"

specfem-orkney-movie --run "$BASE"
The workflow successfully generated:

movie/orkney-surface.mp4
The resulting animation contained 77 frames and was approximately 732 KiB in size.

The animation was visually inspected and approved during the competition.

6. Justification
We selected a temporary Nix environment rather than modifying the cluster's permanent operating system configuration.

This approach:

Avoided rebuilding or rebooting the cluster.

Preserved the existing benchmark software environments.

Required no dedicated GPU.

Avoided modifying the SPECFEM3D binaries or scientific data.

Allowed the existing ParaView visualisation workflow to be reused.

Isolated rendering-specific environment variables from subsequent benchmark execution.

The workaround was applied exclusively to post-processing and did not contribute to the measured SPECFEM3D solver runtimes.

7. Reproducibility considerations
The temporary rendering environment used the nixpkgs flake reference, which was not explicitly pinned to the benchmark repository's locked revision.

The exact Mesa version and realised Nix store path have therefore been recorded to improve traceability.

For future deployments, the rendering dependencies could be incorporated into the project's pinned Nix flake to provide a fully reproducible headless visualisation environment.

2. Why this is worth documenting
The technical distinction that you should understand for judging is:

SPECFEM3D

Produces scientific simulation data
ParaView

Converts scientific data into a visual representation
OpenGL

Provides the graphics rendering interface
Mesa / llvmpipe

Implements graphics rendering using the CPU
Xvfb

Provides a virtual display in a headless environment
Xvfb provides a display, but not necessarily a working graphics renderer. Mesa supplied the missing rendering implementation.

If the judges ask why you didn't simply install graphics drivers permanently, explain that Nix allowed you to solve the problem in an isolated environment without risking the existing benchmark installations.

3. Updated checklist
Submission progress

5/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround

Create README.md

Assemble submission directory

Review all submission files

Submit benchmark
The Mesa documentation is now drafted, but it still needs to be saved into the submission directory. No cluster files have been modified.

Next: the main README.md, which will bring together the software versions, version justification, build process, compiler flags, MPI decomposition, execution commands, benchmark results and HDF5 patch disclosure.

Let's move on to the Readme, short summary of the workflow and the required information
Below is a concise, submission-ready README covering the required technical information without repeating the detailed Mesa workaround documentation.




















































Before saving
There are three details to keep in mind:

Compiler versions: 16.2.0 is confirmed from the linked runtime libraries; the exact build compiler versions have not been independently verified.

Execution commands: We correctly document srun rather than claiming we used mpirun.

Mesa documentation: Remove the duplicated, malformed Mesa store path from the previous draft. The correct path is /nix/store/4pagimvxqnx65d4ac72jyvzmq56yj3wy-mesa-26.3.1.

Submission progress
Submission progress

6/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround

Draft README.md

Assemble submission directory

Review all submission files

Submit benchmark
Next step: assemble everything under ~/uwc-nix-work/submission/specfem3d/, save both documentation files and verify that every required submission file is present.

Here's the readme I had:

# SPECFEM3D_Cartesian
---
## Overview
SPECFEM3D Cartesian **v4.1.1** was executed on the UWC three-node cluster to simulate seismic wave propagation from the Orkney Earthquakein 2014.

The baseline and heavy simulation ran **48 mpi ranks** with a **spatial decomposition of 6x8**.

--- 

## Compilers
We utilised the **GNU** toolchain ( **GCC** / **GFortran 16.2.0**) due to it being already built and tested against our Slurm infrastructure which reduced the time it would have taken for an intel build. 


---

## Build Proccess
SPECFEM3D was built using the `uwc-packeges` Nix flake with the support from the GNU compilers, OpenMPI and parallel HDF5.

### Execution Workflow
Both simulations were executed using the following sequence:

1. Generate the computational mesh.
2. Generate the distributed simulation databases.
3. Execute the seismic wave propagation solver.

The GNU workflow used Slurm's native srun launcher with PMIx instead of invoking mpirun directly.

Verify the resulting scientific outputs.

### ParaView Issue
1. **Problem**:
After the baseline simulation ran successfully, we attempted generating the .mp4 animation using the packaged `ParaView` visualisation workflow. The simulation successfully produced HDF5 and XDMF surface data, `ParaView` failed to render due to the abscence of an OpenGL rendering backend.

2. **Inspection**:
Some inspections were done and the observed errors included failure to initialize the rendering environment by `GLX`, `EGL` and unavailable `OSMesa` support. After inspecting the packaged `ParaView` it was found that the `Mesa`rendering dependencies were unavailabe.

3. **Fix**:
The eventual fix was to create an isolated nix shell containing `Mesa` rather than changing the cluster OS configurtion. The software rendering was then configured through `LLVMpipe` and verified `OpenGL` functionality using `glxinfo`.

Once OpenGL was working we rerendered the animation using `ParaView`.

---

## Benchmark Results

| Metric | Baseline | Heavy |
| --- | --- | --- |
| Mesh generation (s) | 104.766 | 8.211 |
| Database generation (s) | 13.306 | 145.656 |
| Solver runtime (s) | 502.745 | 1566.375 |
| Total runtime (s) | 620.817 | 1720.242 |
| Completed time steps | 7700 | 6000 |
| Receivers collected | 5 | 5 |
| Slurm exit codes | 0 | 0 
| Configuration verification | Passed | Passed |
I got some critique and I was told to change it up a bit, section that they seemed to like are the ParaView Issue,  Benchmark Results, they didn't like the first part of the Build Process, the part containing


1. Generate the computational mesh.
2. Generate the distributed simulation databases.
3. Execute the seismic wave propagation solver.
Because they don't wanna see how I did it since they basically gave us the steps on githup, they wanna hear about tests that we ran, which approach we took and why it's a better option, they want something that shows understanding 

They also mentioned maybe including a dependency tree but idk what that is

The critique makes sense. They want the README to demonstrate your engineering decisions, technical understanding and validation process, rather than repeat the instructions they provided.

Instead of saying what you ran, focus on:

Why: Why GNU, 48 ranks, core binding, parallel HDF5 and Nix?

Validation: What tests did we perform to establish that our approach worked?

Trade-offs: What alternatives were available, and why didn't we choose them?

Evidence: What do our benchmark results tell us?

What is a dependency tree?
A dependency tree illustrates the software components an application relies on to compile and execute.

For example, SPECFEM3D requires MPI for distributed computation and HDF5 for scientific data storage. Parallel HDF5 itself depends on MPI.


Simplified dependency architecture based on your Makefile and linked libraries, rather than the complete Nix dependency graph.
This is particularly relevant to our cluster because Nix dependency management is one of our architectural advantages.

Revised README
I've retained your ParaView and Benchmark Results sections, while restructuring the build section around technical decisions, testing and justification.

SPECFEM3D_Cartesian
Overview
SPECFEM3D Cartesian v4.1.1 was executed on the UWC three-node cluster to simulate seismic wave propagation from the 2014 Orkney earthquake.

Both the baseline and heavy simulations utilised 48 MPI ranks with a 6 × 8 spatial decomposition.

Toolchain Selection
We utilised the GNU toolchain (GCC / GFortran) due to its existing integration with our Nix and Slurm infrastructure.

Rather than introducing an additional Intel build during the competition, we prioritised an already tested software environment, reducing compilation time, dependency conflicts and deployment risks.

Component	Version
SPECFEM3D	4.1.1
GCC / GFortran runtime	16.2.0
Open MPI	5.0.11
Parallel HDF5	1.14.6
PMIx	5.0.11
UCX	1.23.2
Libfabric	2.7.0
Dependency Architecture
SPECFEM3D v4.1.1
├── GNU toolchain
│   ├── GCC
│   └── GFortran
├── Open MPI 5.0.11
│   ├── PMIx 5.0.11
│   ├── UCX 1.23.2
│   └── Libfabric 2.7.0
└── Parallel HDF5 1.14.6
    ├── Fortran bindings
    └── Open MPI 5.0.11
The dependencies were managed through the uwc-packages Nix flake, ensuring a consistent software environment across all three nodes.

Parallel HDF5 and SPECFEM3D utilise the same MPI implementation, avoiding potential incompatibilities between MPI libraries.

Build Approach
SPECFEM3D was packaged declaratively using Nix rather than manually installing its dependencies across individual nodes.

This approach provides dependency isolation, consistent builds and improved reproducibility while reducing the risk of conflicting software environments between benchmarks.

The package can be built from the uwc-packages repository using:

nix build "git+file:$PWD#specfem3d" --no-link --print-out-paths
The effective compilation configuration utilised:

gcc for C compilation.

gfortran for Fortran compilation.

mpif90 for MPI-enabled Fortran compilation.

-O2 for compiler optimisation.

-g for debugging information.

USE_HDF5 for HDF5 functionality.

The effective Makefile and build script are included in the submission.

HDF5 Compatibility
During preliminary testing, an incompatibility was identified between SPECFEM3D v4.1.1 and HDF5 1.14.6.

The original implementation incorrectly resized an integer attribute datatype according to the length of its attribute name.

An independent Fortran test isolated the failure to the datatype resizing operation. An existing upstream fix was subsequently backported from commit:

4f8b2995c71664920995b000e00b7e1ef3f6c161

The patch removes the incorrect resizing operation without modifying the prescribed simulation inputs or numerical algorithms.

The patched implementation was validated through baseline mesher tests at 6, 32 and 48 MPI ranks, a heavy mesher test at 48 ranks, and a shortened 200-step simulation.

The patch file and supporting technical explanation are included in the submission.

Parallelisation Strategy
The cluster consists of three nodes, each containing 16 physical CPU cores.

We selected 48 MPI ranks to utilise all physical cores while avoiding potential resource contention associated with assigning multiple MPI processes to the same physical core.

A 6 × 8 spatial decomposition was selected because it divides both prescribed horizontal mesh resolutions evenly and had been validated during preliminary testing.

Parameter	Baseline	Heavy
NPROC	48	48
NPROC_XI	6	6
NPROC_ETA	8	8
NEX_XI	144	288
NEX_ETA	96	192
NREGIONS	5	5
NSTEP	7700	6000
DT	0.0055	0.00275
MOVIE_SURFACE	True	False
CREATE_SHAKEMAP	True	False
Both simulations maintained the same MPI decomposition, allowing the increased computational cost of the heavy configuration to be observed without changing the allocated hardware resources.

MPI Execution
Slurm's native srun launcher was used with PMIx instead of invoking mpirun directly.

This allowed Slurm to manage process placement, CPU affinity, execution accounting and failure handling within the allocated resources.

The following launcher configuration was used for both simulations:

srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 ./bin/xmeshfem3D

srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 ./bin/xgenerate_databases

srun --mpi=pmix --nodes=3 --ntasks=48 --ntasks-per-node=16 --cpus-per-task=1 --cpu-bind=cores --kill-on-bad-exit=1 ./bin/xspecfem3D
The exact executed commands are preserved in the respective commands.txt files.

Validation and Testing
Before executing the full simulations, the following checks were performed:

Verified executable accessibility across all three nodes.

Confirmed MPI task distribution of 16 ranks per node.

Validated the HDF5 compatibility patch through preliminary mesher and shortened simulation tests.

Verified that the spatial decomposition matched the allocated MPI ranks.

Following execution, both simulations were checked for successful completion, expected time-step counts, receiver collection, configuration consistency and successful Slurm exit codes.

For the heavy simulation, the maximum suggested timestep was approximately 0.0036 seconds, confirming that the prescribed timestep of 0.00275 seconds remained below the reported stability limit.

ParaView Issue
Problem
After the baseline simulation ran successfully, we attempted to generate the MP4 animation using the packaged ParaView visualisation workflow.

Although the simulation successfully produced HDF5 and XDMF surface data, ParaView failed to render due to the absence of a functional OpenGL rendering backend.

Inspection
The observed errors included failures to initialise GLX and EGL, alongside unavailable OSMesa support.

Although Xvfb provided a virtual display, the environment lacked an accessible software rendering implementation required to initialise an OpenGL context.

Fix
The eventual solution was to create an isolated Nix shell containing Mesa rather than modifying the cluster's operating system configuration.

Software rendering was configured through Mesa's llvmpipe renderer, and OpenGL functionality was independently verified using glxinfo.

Once OpenGL was functional, the animation was rendered successfully using ParaView.

This approach preserved the existing benchmark environments, avoided a system rebuild and enabled CPU-based rendering without requiring a dedicated GPU.

The resulting 77-frame MP4 animation was demonstrated and approved during the competition.

Benchmark Results
Metric	Baseline	Heavy
Mesh generation (s)	104.766	8.211
Database generation (s)	13.306	145.656
Solver runtime (s)	502.745	1566.375
Total runtime (s)	620.817	1720.242
Completed time steps	7700	6000
Receivers collected	5/5	5/5
Slurm exit codes	0:0	0:0
Configuration verification	Passed	Passed
Performance Analysis
The heavy configuration doubled the mesh resolution in both horizontal directions, resulting in a fourfold increase in horizontal mesh elements.

Metric	Baseline	Heavy
Horizontal mesh elements	13,824	55,296
Mean solver time per step (s)	0.06468	0.25871
Relative time per step	1.00×	4.00×
Relative solver runtime	1.00×	3.12×
The approximately fourfold increase in computation time per step corresponds closely to the increase in horizontal mesh resolution.

Despite this increase, the overall solver runtime increased by approximately 3.12 times because the heavy simulation required fewer time steps.

Both configurations completed successfully using identical hardware allocations. Alternative MPI decompositions and Intel compiler performance remain potential areas for further optimisation but were not comparatively benchmarked on the competition cluster.

Why the performance analysis is particularly useful
Your results contain an interesting observation that goes beyond simply reporting execution times.

Mesh resolution versus computation time
Horizontal mesh elements

Baseline
13,824

Heavy
55,296

Mean solver time per step

Baseline
0.06468 s

Heavy
0.25871 s

Both quantities increased by approximately four times while the MPI rank count remained constant.
This demonstrates that you actually examined the benchmark results rather than merely recording them. It is not proof of linear computational complexity, since the vertical mesh configuration and other parameters also changed.

Generating the actual Nix dependency tree
If you want to include genuine dependency evidence alongside the simplified tree, run this on the head node:

nix-store --query --tree \
/nix/store/3xmw5mgq4ijy9hsywr6g34rsbprpfgpw-specfem3d-orkney-4.1.1

This is a read-only command. It will not rebuild or modify anything.

The output may be quite large, so I would retain the simplified dependency tree in the README and include the complete tree in a separate dependency-tree.txt file.

Important: The preliminary HDF5 tests were conducted during the team's package development, whereas the full baseline and heavy runs were conducted on the competition cluster. Keep that distinction when discussing your personal contributions. Also, avoid claiming that GNU or the 6 × 8 decomposition was the fastest option without comparative benchmark evidence.

for the dependencies where'd you get PMIx... and UCX..
Matter of fact, where'd you get the dependencies and their versions?
I extracted the dependencies and their versions directly from the terminal output you provided earlier, specifically from:

ldd "$BASE/bin/xspecfem3D"

The ldd command lists the shared libraries required by an executable, including indirect dependencies.

Because we use Nix, the library paths conveniently contain the package names and versions.

1. Evidence from your terminal output
These are excerpts from your actual ldd output:

Dependency

Nix store path excerpt

Version

Open MPI

openmpi-5.0.11/lib/libmpi.so.40

5.0.11

Parallel HDF5

hdf5-fortran-mpi-1.14.6/lib/libhdf5.so.310

1.14.6

GFortran

gfortran-16.2.0-lib/lib/libgfortran.so.5

16.2.0

GCC

gcc-16.2.0-lib/lib/libgcc_s.so.1

16.2.0

PMIx

pmix-5.0.11/lib/libpmix.so.2

5.0.11

UCX

ucx-1.23.2/lib/libucp.so.0

1.23.2

Libfabric

libfabric-2.7.0/lib/libfabric.so.1

2.7.0

For example, your exact PMIx output was:

libpmix.so.2 => /nix/store/4sfa1s3nimviw21xc9l0l56z38msl3k8-pmix-5.0.11/lib/libpmix.so.2
And your UCX output was:

libucp.so.0 => /nix/store/1fylicmc4p8b3srqdp7avbxki6ygx9y6-ucx-1.23.2/lib/libucp.so.0
None of these versions were guessed or obtained from the internet.

2. What do these dependencies actually do?
Dependency

Function

GCC

Compiles C source code

GFortran

Compiles Fortran source code

Open MPI

Enables communication between MPI processes

HDF5

Stores scientific data and simulation outputs

PMIx

Coordinates MPI process startup and management, including integration with Slurm

UCX

Provides high-performance communication infrastructure

Libfabric

Provides interfaces for high-performance network communication

3. How did I identify the compilers?
Your effective-Makefile explicitly contained:

FC = gfortran
CC = gcc

MPIFC = /nix/store/d0hd3yqirbw37frjyxrfva2p7fv6zs70-openmpi-5.0.11-dev/bin/mpif90

HDF5 = yes
It also contained:

CFLAGS = -g -O2 $(CPPFLAGS)
That is where I obtained the compiler names, optimisation flags and HDF5 configuration.

The compiler runtime versions came from ldd, rather than executing the compilers themselves.

4. Was the dependency tree accurate?
The package names and versions are verified, but the precise hierarchical relationships in my simplified dependency tree were inferred from the software architecture.

ldd provides a flattened list of dependencies, not their complete hierarchy. It also does not prove that UCX or Libfabric was actively selected as the communication transport during our runs.

To obtain the actual Nix runtime dependency tree, run:

nix-store --query --tree \
/nix/store/3xmw5mgq4ijy9hsywr6g34rsbprpfgpw-specfem3d-orkney-4.1.1

To obtain just the package's immediate Nix store references:

nix-store --query --references \
/nix/store/3xmw5mgq4ijy9hsywr6g34rsbprpfgpw-specfem3d-orkney-4.1.1

Both commands are read-only.

I'd recommend running these before finalising the dependency tree so that everything in the README is backed by actual cluster evidence.

Here's the final Readme it's approved

# SPECFEM3D_Cartesian
---
## Overview
SPECFEM3D Cartesian **v4.1.1** was executed on the UWC three-node cluster to simulate seismic wave propagation from the Orkney Earthquakein 2014.

The baseline and heavy simulation ran **48 mpi ranks** with a **spatial decomposition of 6x8**.

--- 

## Compilers
We utilised the **GNU** toolchain ( **GCC** / **GFortran 16.2.0**) due to it being already built and tested against our Slurm infrastructure which reduced the time it would have taken for an intel build. 

## Dependency Tree
```
SPECFEM3D v4.1.1
├── GNU toolchain
│   ├── GCC
│   └── GFortran
├── Open MPI 5.0.11
│   ├── PMIx 5.0.11
│   ├── UCX 1.23.2
│   └── Libfabric 2.7.0
└── Parallel HDF5 1.14.6
    └── Open MPI 5.0.11
```

---

## Build Proccess
SPECFEM3D was built using the `uwc-packeges` Nix flake with the support from the GNU compilers, OpenMPI and parallel HDF5.

### Tests and Validations

Before executing the full simulations, we verified executable accessibility across all three nodes,confirmed the MPI task distribution of 16 ranks per node and did verifications of HDF5 compatibility to the patch through shortened simulation tests.

### MPI Implementation

Instead of using OpenMPI's mpirun, we used Slurm's srun to start MPI processes. This was done to let slurm control how the proccesses run, including handling failures and where they can run on the cluster.

### ParaView Issue
1. **Problem**:
After the baseline simulation ran successfully, we attempted generating the .mp4 animation using the packaged `ParaView` visualisation workflow. The simulation successfully produced HDF5 and XDMF surface data, `ParaView` failed to render due to the abscence of an OpenGL rendering backend.

2. **Inspection**:
Some inspections were done and the observed errors included failure to initialize the rendering environment by `GLX`, `EGL` and unavailable `OSMesa` support. After inspecting the packaged `ParaView` it was found that the `Mesa`rendering dependencies were unavailabe.

3. **Fix**:
The eventual fix was to create an isolated nix shell containing `Mesa` rather than changing the cluster OS configurtion. The software rendering was then configured through `LLVMpipe` and verified `OpenGL` functionality using `glxinfo`.

Once OpenGL was working we rerendered the animation using `ParaView`.

---

## Benchmark Results

| Metric | Baseline | Heavy |
| --- | --- | --- |
| Mesh generation (s) | 104.766 | 8.211 |
| Database generation (s) | 13.306 | 145.656 |
| Solver runtime (s) | 502.745 | 1566.375 |
| Total runtime (s) | 620.817 | 1720.242 |
| Completed time steps | 7700 | 6000 |
| Receivers collected | 5 | 5 |
| Slurm exit codes | 0 | 0 
| Configuration verification | Passed | Passed |
Still in vscode rn tho

Since the README has been approved, we'll retain your version and move on to assembling the submission.

1. Save the README in VS Code
Press Ctrl + Shift + S and save it as README.md.

If you're connected to the head node through VS Code Remote SSH, save it directly to:

/home/scc/uwc-nix-work/submission/specfem3d/README.md
Create the destination directory on the head node first if necessary:

mkdir -p ~/uwc-nix-work/submission/specfem3d

If you're using VS Code locally on Windows or WSL, save it locally for now. We can transfer it using SCP.

2. Updated submission checklist
Submission progress

6/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround

Complete and approve README.md

Assemble submission directory

Review all submission files

Submit benchmark
3. Remaining submission files
We still need to copy the binaries, build scripts, HDF5 patch, configuration files, baseline and heavy outputs, execution commands and MP4 into the submission directory.

Your approved README does not explicitly include the compiler flags or exact execution commands requested by the organisers. We'll preserve those separately through effective-Makefile and commands.txt, although adding a short reference to those files in the README would ensure the requirements are addressed explicitly.

Is your VS Code currently running locally on Windows/WSL, or are you connected to the head node through Remote SSH? That determines how we transfer the README before assembling everything.

[scc@head:~]$ ls
BEST     io500-run       matlab-installer  step2.sh   uwc-gcroots   uwc-packages
gcroots  jargon-cluster  matlab-jobs       uwc-extra  uwc-nix-work

[scc@head:~]$ mkdir -p ~/uwc-nix-work/submission/specfem3d

[scc@head:~]$ cd ~/uwc-nix-work/submission/specfem3
-bash: cd: /home/scc/uwc-nix-work/submission/specfem3: No such file or directory

[scc@head:~]$ cd uwc-nix-work/submission/specfem3
-bash: cd: uwc-nix-work/submission/specfem3: No such file or directory

[scc@head:~]$ cd uwc-nix-work/submission

[scc@head:~/uwc-nix-work/submission]$ ls
ecsim  ecsim-final  exahype  hpcg  hpl  io500  specfem3d  wrf

[scc@head:~/uwc-nix-work/submission]$ cd specfem3d/

[scc@head:~/uwc-nix-work/submission/specfem3d]$ nano Readme.md

[scc@head:~/uwc-nix-work/submission/specfem3d]$ ls
Readme.md

[scc@head:~/uwc-nix-work/submission/specfem3d]$ cat Readme.md
# SPECFEM3D_Cartesian
---
## Overview
SPECFEM3D Cartesian **v4.1.1** was executed on the UWC three-node cluster to simulate seismic wave propagation from the Orkney Earthquakein 2014.

The baseline and heavy simulation ran **48 mpi ranks** with a **spatial decomposition of 6x8**.

---

## Compilers
We utilised the **GNU** toolchain ( **GCC** / **GFortran 16.2.0**) due to it being already built and tested against our Slurm infrastructure which reduced the time it would have taken for an intel build.

## Dependency Tree
SPECFEM3D v4.1.1
├── GNU toolchain
│   ├── GCC
│   └── GFortran
├── Open MPI 5.0.11
│   ├── PMIx 5.0.11
│   ├── UCX 1.23.2
│   └── Libfabric 2.7.0
└── Parallel HDF5 1.14.6
    └── Open MPI 5.0.11


---

## Build Proccess
SPECFEM3D was built using the uwc-packeges Nix flake with the support from the GNU compilers, OpenMPI and parallel HDF5.

### Tests and Validations

Before executing the full simulations, we verified executable accessibility across all three nodes,confirmed the MPI task distribution of 16 ranks per node and did verifications of HDF5 compatibility to the patch through shortened simulation tests.

### MPI Implementation

Instead of using OpenMPI's mpirun, we used Slurm's srun to start MPI processes. This was done to let slurm control how the proccesses run, including handling failures and where they can run on the cluster.

### ParaView Issue
1. **Problem**:
After the baseline simulation ran successfully, we attempted generating the .mp4 animation using the packaged ParaView visualisation workflow. The simulation successfully produced HDF5 and XDMF surface data, ParaView failed to render due to the abscence of an OpenGL rendering backend.

2. **Inspection**:
Some inspections were done and the observed errors included failure to initialize the rendering environment by GLX, EGL and unavailable OSMesa support. After inspecting the packaged ParaView it was found that the Mesarendering dependencies were unavailabe.

3. **Fix**:
The eventual fix was to create an isolated nix shell containing Mesa rather than changing the cluster OS configurtion. The software rendering was then configured through LLVMpipe and verified OpenGL functionality using glxinfo.

Once OpenGL was working we rerendered the animation using ParaView.

---

## Benchmark Results

| Metric | Baseline | Heavy |
| --- | --- | --- |
| Mesh generation (s) | 104.766 | 8.211 |
| Database generation (s) | 13.306 | 145.656 |
| Solver runtime (s) | 502.745 | 1566.375 |
| Total runtime (s) | 620.817 | 1720.242 |
| Completed time steps | 7700 | 6000 |
| Receivers collected | 5 | 5 |
| Slurm exit codes | 0 | 0
| Configuration verification | Passed | Passed |


[scc@head:~/uwc-nix-work/submission/specfem3d]$
The README is successfully saved on the head node. We can now assemble the submission without modifying the original benchmark results.

Step 1 — Set the directory paths
Run everything below on the head node.

BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"
HEAVY="$HOME/uwc-nix-work/results/specfem3d/heavy-20261208-053922"
SUB="$HOME/uwc-nix-work/submission/specfem3d"

Rename the README to match the competition's required filename:

mv "$SUB/Readme.md" "$SUB/README.md"

Step 2 — Create the submission structure
mkdir -p "$SUB"/{bin,scripts,baseline,heavy,visualisation,provenance}
mkdir -p "$SUB"/{baseline,heavy}/OUTPUT_FILES

Step 3 — Copy the binaries and compilation scripts
cp -L "$BASE"/bin/* "$SUB/bin/"
cp -L "$BASE"/scripts/* "$SUB/scripts/"

This includes the HDF5 patch and its supporting documentation.

Step 4 — Copy baseline and heavy results
for CASE in baseline heavy; do
    if [ "$CASE" = baseline ]; then
        RUN="$BASE"
    else
        RUN="$HEAVY"
    fi

    cp -rL "$RUN/DATA" "$SUB/$CASE/"

    cp "$RUN/OUTPUT_FILES/seismograms.h5" \
       "$SUB/$CASE/OUTPUT_FILES/"

    cp "$RUN"/OUTPUT_FILES/output_*.txt \
       "$SUB/$CASE/OUTPUT_FILES/"

    cp "$RUN"/{commands.txt,timing.json,result.json,run.json} \
       "$SUB/$CASE/"
done

This preserves the actual configuration files and required scientific outputs without copying unnecessary intermediate databases.

Step 5 — Copy the approved animation
cp "$BASE/movie/orkney-surface.mp4" "$SUB/visualisation/"

Step 6 — Collect supporting evidence
Save the actual Nix dependency tree:

nix-store --query --tree \
/nix/store/3xmw5mgq4ijy9hsywr6g34rsbprpfgpw-specfem3d-orkney-4.1.1 \
> "$SUB/provenance/dependency-tree.txt"

Save the linked library information:

ldd "$BASE/bin/xspecfem3D" \
> "$SUB/provenance/linked-libraries.txt"

Save the Slurm accounting evidence:

sacct -j 126 \
--format=JobID,JobName%22,State,Elapsed,ExitCode,MaxRSS \
> "$SUB/provenance/slurm-accounting.txt"

Step 7 — Inspect the submission
cd "$SUB"
find . -type f | sort

Check the total submission size:

du -sh "$SUB"

Check whether the baseline and heavy binaries are identical:

for BIN in xmeshfem3D xgenerate_databases xspecfem3D; do
    sha256sum "$BASE/bin/$BIN" "$HEAVY/bin/$BIN"
done

If the corresponding hashes match, we only need one set of binaries.

Submission checklist
Submission progress

6/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround

Complete and approve README.md

Assemble submission directory

Review all submission files

Submit benchmark
Remaining considerations: The separate Mesa workaround document has been drafted but not saved. Your approved README also lacks explicit compiler flags and execution commands, although these will be included in the supporting files. We should add a short technical appendix to satisfy those requirements without rewriting your approved content.

Send me the output of Step 7, and we'll cross-reference the final directory against all five official submission requirements.

[scc@head:~/uwc-nix-work/submission/specfem3d]$ BASE="$HOME/uwc-nix-work/results/specfem3d/baseline-20261208-041457"
HEAVY="$HOME/uwc-nix-work/results/specfem3d/heavy-20261208-053922"
SUB="$HOME/uwc-nix-work/submission/specfem3d"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ mv "$SUB/Readme.md" "$SUB/README.md"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ mkdir -p "$SUB"/{bin,scripts,baseline,heavy,visualisation,provenance}
mkdir -p "$SUB"/{baseline,heavy}/OUTPUT_FILES

[scc@head:~/uwc-nix-work/submission/specfem3d]$ cp -L "$BASE"/bin/* "$SUB/bin/"
cp -L "$BASE"/scripts/* "$SUB/scripts/"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ for CASE in baseline heavy; do
    if [ "$CASE" = baseline ]; then
        RUN="$BASE"
    else
        RUN="$HEAVY"
    fi

    cp -rL "$RUN/DATA" "$SUB/$CASE/"

    cp "$RUN/OUTPUT_FILES/seismograms.h5" \
       "$SUB/$CASE/OUTPUT_FILES/"

    cp "$RUN"/OUTPUT_FILES/output_*.txt \
       "$SUB/$CASE/OUTPUT_FILES/"

    cp "$RUN"/{commands.txt,timing.json,result.json,run.json} \
       "$SUB/$CASE/"
done

[scc@head:~/uwc-nix-work/submission/specfem3d]$ cp "$BASE/movie/orkney-surface.mp4" "$SUB/visualisation/"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ nix-store --query --tree \
/nix/store/3xmw5mgq4ijy9hsywr6g34rsbprpfgpw-specfem3d-orkney-4.1.1 \
> "$SUB/provenance/dependency-tree.txt"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ ldd "$BASE/bin/xspecfem3D" \
> "$SUB/provenance/linked-libraries.txt"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ sacct -j 126 \
--format=JobID,JobName%22,State,Elapsed,ExitCode,MaxRSS \
> "$SUB/provenance/slurm-accounting.txt"

[scc@head:~/uwc-nix-work/submission/specfem3d]$ cd "$SUB"
find . -type f | sort
./baseline/commands.txt
./baseline/DATA/CMTSOLUTION
./baseline/DATA/meshfem3D_files/flat1.dat
./baseline/DATA/meshfem3D_files/flat2.dat
./baseline/DATA/meshfem3D_files/flat3.dat
./baseline/DATA/meshfem3D_files/flat4.dat
./baseline/DATA/meshfem3D_files/flat5.dat
./baseline/DATA/meshfem3D_files/interfaces.dat
./baseline/DATA/meshfem3D_files/Mesh_Par_file
./baseline/DATA/Par_file
./baseline/DATA/STATIONS
./baseline/DATA/STATIONS_FILTERED
./baseline/OUTPUT_FILES/output_generate_databases.txt
./baseline/OUTPUT_FILES/output_list_sources.txt
./baseline/OUTPUT_FILES/output_list_stations.txt
./baseline/OUTPUT_FILES/output_meshfem3D.txt
./baseline/OUTPUT_FILES/output_solver.txt
./baseline/OUTPUT_FILES/seismograms.h5
./baseline/result.json
./baseline/run.json
./baseline/timing.json
./bin/xgenerate_databases
./bin/xmeshfem3D
./bin/xspecfem3D
./heavy/commands.txt
./heavy/DATA/CMTSOLUTION
./heavy/DATA/meshfem3D_files/flat1.dat
./heavy/DATA/meshfem3D_files/flat2.dat
./heavy/DATA/meshfem3D_files/flat3.dat
./heavy/DATA/meshfem3D_files/flat4.dat
./heavy/DATA/meshfem3D_files/flat5.dat
./heavy/DATA/meshfem3D_files/interfaces.dat
./heavy/DATA/meshfem3D_files/Mesh_Par_file
./heavy/DATA/Par_file
./heavy/DATA/STATIONS
./heavy/DATA/STATIONS_FILTERED
./heavy/OUTPUT_FILES/output_generate_databases.txt
./heavy/OUTPUT_FILES/output_list_sources.txt
./heavy/OUTPUT_FILES/output_list_stations.txt
./heavy/OUTPUT_FILES/output_meshfem3D.txt
./heavy/OUTPUT_FILES/output_solver.txt
./heavy/OUTPUT_FILES/seismograms.h5
./heavy/result.json
./heavy/run.json
./heavy/timing.json
./provenance/dependency-tree.txt
./provenance/linked-libraries.txt
./provenance/slurm-accounting.txt
./README.md
./scripts/0001-fix-hdf5-integer-attribute.patch
./scripts/build-specfem3d.sh
./scripts/effective-Makefile
./scripts/ORKNEY-PATCH-NOTE.md
./visualisation/orkney-surface.mp4

[scc@head:~/uwc-nix-work/submission/specfem3d]$ du -sh "$SUB"
7.3M    /home/scc/uwc-nix-work/submission/specfem3d

[scc@head:~/uwc-nix-work/submission/specfem3d]$ for BIN in xmeshfem3D xgenerate_databases xspecfem3D; do
    sha256sum "$BASE/bin/$BIN" "$HEAVY/bin/$BIN"
done
02c7f6706f724217a04b327a8401e2e9be0c431e38e517f832b89b86a10857fa  /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/bin/xmeshfem3D
02c7f6706f724217a04b327a8401e2e9be0c431e38e517f832b89b86a10857fa  /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/bin/xmeshfem3D
1e1155df3993b845aa1826507caf6510772ddbed82de69f52987b0f4a84482d4  /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/bin/xgenerate_databases
1e1155df3993b845aa1826507caf6510772ddbed82de69f52987b0f4a84482d4  /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/bin/xgenerate_databases
3e457666801aab55331f069a01289d3d26e2fbc1582d0b25fc950933015f031a  /home/scc/uwc-nix-work/results/specfem3d/baseline-20261208-041457/bin/xspecfem3D
3e457666801aab55331f069a01289d3d26e2fbc1582d0b25fc950933015f031a  /home/scc/uwc-nix-work/results/specfem3d/heavy-20261208-053922/bin/xspecfem3D

[scc@head:~/uwc-nix-work/submission/specfem3d]$
The submission directory has been assembled successfully. Its total size is only 7.3 MB, and all three executable hashes match between the baseline and heavy runs. Therefore, we only need one set of binaries.

1. Submission requirements verification
Requirement

Status

README.md

Present

Compiler and dependency versions

Present

Compilation scripts

Present

Compiler flags — effective Makefile

Present

Three compiled executables

Present

Baseline seismograms

Present

Baseline output logs

Present

Heavy seismograms

Present

Heavy output logs

Present

MPI decomposition configurations

Present

Exact execution commands

Present

Approved MP4 animation

Present

HDF5 patch and explanation

Present

Slurm accounting evidence

Present

Nix dependency tree

Present

2. Final submission structure
specfem3d/
├── README.md
├── baseline/
│   ├── DATA/
│   ├── OUTPUT_FILES/
│   ├── commands.txt
│   ├── result.json
│   ├── run.json
│   └── timing.json
├── heavy/
│   ├── DATA/
│   ├── OUTPUT_FILES/
│   ├── commands.txt
│   ├── result.json
│   ├── run.json
│   └── timing.json
├── bin/
│   ├── xgenerate_databases
│   ├── xmeshfem3D
│   └── xspecfem3D
├── scripts/
│   ├── 0001-fix-hdf5-integer-attribute.patch
│   ├── build-specfem3d.sh
│   ├── effective-Makefile
│   └── ORKNEY-PATCH-NOTE.md
├── provenance/
│   ├── dependency-tree.txt
│   ├── linked-libraries.txt
│   └── slurm-accounting.txt
└── visualisation/
    └── orkney-surface.mp4
3. Final integrity checks
Check that the required scientific outputs and supporting evidence are not empty:

ls -lh "$SUB"/{baseline,heavy}/OUTPUT_FILES/seismograms.h5
ls -lh "$SUB"/visualisation/
ls -lh "$SUB"/provenance/

Confirm both solver logs indicate successful completion:

grep "End of the simulation" \
"$SUB"/{baseline,heavy}/OUTPUT_FILES/output_solver.txt

Check for broken symbolic links:

find "$SUB" -xtype l

The last command should return nothing.

4. Submission progress
Submission progress

7/9 completed

Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement with mentor

Demonstrate animation to organiser

Document Mesa rendering workaround in README

Complete and approve README.md

Assemble submission directory

Review and verify submission files

Submit benchmark
Remaining considerations: Your approved README already covers the Mesa workaround, so a separate document is optional. The compiler flags and execution commands are present in supporting files rather than explicitly in the README. Also, the binaries are dynamically linked against Nix store libraries, so they are not standalone portable executables.

Once the final integrity checks pass, we can archive the submission and transfer it to your laptop using SCP.

[scc@head:~/uwc-nix-work/submission/specfem3d]$ ls -lh "$SUB"/{baseline,heavy}/OUTPUT_FILES/seismograms.h5
ls -lh "$SUB"/visualisation/
ls -lh "$SUB"/provenance/
-rw-r--r-- 1 scc scc 487K Dec  8 15:50 /home/scc/uwc-nix-work/submission/specfem3d/baseline/OUTPUT_FILES/seismograms.h5
-rw-r--r-- 1 scc scc 380K Dec  8 15:50 /home/scc/uwc-nix-work/submission/specfem3d/heavy/OUTPUT_FILES/seismograms.h5
total 732K
-rw-r--r-- 1 scc scc 732K Dec  8 15:50 orkney-surface.mp4
total 44K
-rw-r--r-- 1 scc scc  31K Dec  8 15:50 dependency-tree.txt
-rw-r--r-- 1 scc scc 5.5K Dec  8 15:50 linked-libraries.txt
-rw-r--r-- 1 scc scc  790 Dec  8 15:50 slurm-accounting.txt

[scc@head:~/uwc-nix-work/submission/specfem3d]$ grep "End of the simulation" \
"$SUB"/{baseline,heavy}/OUTPUT_FILES/output_solver.txt
/home/scc/uwc-nix-work/submission/specfem3d/baseline/OUTPUT_FILES/output_solver.txt: End of the simulation
/home/scc/uwc-nix-work/submission/specfem3d/heavy/OUTPUT_FILES/output_solver.txt: End of the simulation

[scc@head:~/uwc-nix-work/submission/specfem3d]$ find "$SUB" -xtype l

[scc@head:~/uwc-nix-work/submission/specfem3d]$
All final integrity checks passed. The submission is ready to archive and transfer.

Validation

Result

Baseline seismograms

487 KB — Passed

Heavy seismograms

380 KB — Passed

MP4 animation

732 KB — Passed

Dependency evidence

Present

Slurm accounting

Present

Baseline simulation completion

Passed

Heavy simulation completion

Passed

Broken symbolic links

None

Binary hash comparison

Identical

Step 1 — Archive the submission
On the head node, run:

cd ~/uwc-nix-work/submission

tar -czf specfem3d.tar.gz specfem3d/

ls -lh specfem3d.tar.gz

Verify archive integrity:

gzip -t specfem3d.tar.gz && echo "Archive integrity OK"

Step 2 — Transfer to your laptop
Open a separate local WSL terminal, not the SSH session:

scp scc@100.72.53.58:/home/scc/uwc-nix-work/submission/specfem3d.tar.gz /mnt/c/Users/Mcpet/Downloads/

Open your Downloads folder:

explorer.exe 'C:\Users\Mcpet\Downloads'

Final submission checklist
Submission progress

8/9 completed
Verify benchmark outputs

Inspect MP4 visually

Resolve HDF5 patch requirement

Demonstrate animation to organiser

Document Mesa rendering workaround

Complete and approve README

Assemble submission directory

Review and verify submission files


Submit benchmark
The only outstanding step is submission itself. The compiler flags and exact execution commands are included in supporting files rather than the approved README, and the executables depend on the Nix runtime environment.

No further benchmark runs or modifications to the cluster are necessary for this submission.

We don't have to turn it into a tar file
No need to archive it. We can transfer the entire specfem3d directory recursively using SCP.

Run this from your local WSL terminal:

scp -r scc@100.72.53.58:/home/scc/uwc-nix-work/submission/specfem3d /mnt/c/Users/Mcpet/Downloads/

Then open the folder:

explorer.exe 'C:\Users\Mcpet\Downloads\specfem3d'

This preserves the complete directory structure and all submission files.

If the submission is being collected directly from the cluster, you don't need to transfer anything either. The completed submission is already located at:

/home/scc/uwc-nix-work/submission/specfem3d/
All required files have been assembled and the integrity checks have passed.

How do i open file exploerer and show the cluster's files?
Since you're using Windows, the easiest way to browse the cluster's files graphically is through WinSCP, using your existing NetBird connection.

Option 1 — WinSCP (Windows file browser)
Download and install WinSCP.

Open WinSCP and enter:

Setting

Value

File protocol

SFTP

Host name

100.72.53.58

Port

22

Username

scc

Configure your SSH key under Advanced → SSH → Authentication if required.

Click Login.

Navigate to:

/home/scc/uwc-nix-work/submission/
You can then browse, copy and transfer the cluster's files graphically.

Option 2 — VS Code Remote SSH
Since you already have VS Code, this may be quicker.

Press Ctrl + Shift + P, select Remote-SSH: Connect to Host, and enter:

ssh scc@100.72.53.58

Once connected, select File → Open Folder and enter:

/home/scc/uwc-nix-work/submission/
All the benchmark submission folders will appear in the VS Code Explorer.

I'd use WinSCP if you want to drag and drop files between the cluster and your laptop. Both options require your NetBird connection to remain active.

Submitted, time to study

Let's go over what the benchmark is
How we ran the benchmark
what it's bounds are (like what brings it down)
Any problems encountered
What we did to fix those and why

Explain in simple terms

SPECFEM3D — Competition study guide
The main thing you need to understand for the judges is what the software computes, how it distributes the work, what limits its performance, and why we made our technical decisions.

1. What is the benchmark?
SPECFEM3D Cartesian is scientific simulation software that models how seismic waves propagate through the Earth.

Our particular benchmark simulated the 2014 Orkney earthquake in South Africa.

SDSC Researchers Win NVIDIA’s 2015 Global Impact Award
SPECFEM3D_Cartesian
PPT - Spectral Elements PowerPoint Presentation, free download - ID:822487
The software takes information about:

The location and characteristics of the earthquake.

The geometry and material properties of the Earth.

The locations of seismic recording stations.

The duration and resolution of the simulation.

It then numerically solves equations describing how the ground moves as seismic waves travel through it.

What is the spectral element method?
The Earth is too complicated to simulate as one continuous object directly. Instead, SPECFEM3D divides the region into many smaller elements called spectral elements.


Simplified two-dimensional illustration. The actual simulation uses three-dimensional elements.
Within each element, the software uses high-order polynomials to approximate the movement of the ground.

This makes it possible to solve complicated physical equations numerically with high accuracy.

What were our two simulations?
Parameter

Baseline

Heavy

Horizontal mesh resolution

144 × 96

288 × 192

Horizontal elements

13,824

55,296

Time steps

7,700

6,000

Time step size

0.0055 s

0.00275 s

MPI ranks

48

48

Surface animation

Enabled

Disabled

The heavy benchmark is more computationally demanding because it uses a finer mesh, meaning there are more elements to calculate at every time step.

2. How did we run the benchmark?
A. Nix and our software environment
We used Nix to manage the software and its dependencies instead of manually installing everything on each node.

Software

Purpose

GCC

Compiles C code

GFortran

Compiles Fortran code

Open MPI

Allows processes to communicate

Parallel HDF5

Allows distributed processes to work with scientific data files

PMIx

Helps manage MPI process startup and coordination

UCX

High-performance communication infrastructure

Libfabric

High-performance networking interfaces

Slurm

Allocates and manages cluster resources

Nix ensures that the software uses consistent dependencies across the cluster.

For example, we wanted SPECFEM3D and parallel HDF5 to use the same MPI implementation to avoid compatibility problems.

B. Why did we use GNU instead of Intel?
Our GNU package was already built, tested and integrated with our Slurm infrastructure.

Using it reduced the risk of encountering new compilation or compatibility problems during the competition.

We did not establish that GNU was faster than Intel. We selected GNU because it was the more reliable and readily available option.

C. How did we distribute the workload?
Our cluster had three nodes, each with 16 physical CPU cores.


One MPI process per physical CPU core.
We used 48 MPI ranks because:

3
×
16
=
48
3×16=48
Although the processors support simultaneous multithreading, assigning multiple MPI processes to one physical core can introduce competition for CPU resources and cache.

We therefore used one MPI rank per physical core.

D. What does the 6 × 8 decomposition mean?
We divided the horizontal simulation domain into 48 smaller regions.


Conceptual domain decomposition; not the actual rank-to-node mapping.
Each MPI rank calculates its own portion of the simulation and communicates with neighbouring ranks to exchange information across their boundaries.

The decomposition works for both meshes because their dimensions are divisible by 6 and 8.

Elements per rank horizontally

Baseline

Heavy

XI direction

144 ÷ 6 = 24

288 ÷ 6 = 48

ETA direction

96 ÷ 8 = 12

192 ÷ 8 = 24

Total

288

1,152

We chose this decomposition because it was compatible with our hardware allocation and had already been tested. We did not establish that it was the optimal decomposition.

E. What did Slurm do?
We used srun instead of mpirun to launch our MPI processes.

Slurm: decides where processes run and manages their allocated resources.

MPI: allows those processes to communicate.

PMIx: helps coordinate process startup between the two.

The --cpu-bind=cores option restricted processes to their assigned cores, helping reduce unnecessary process migration.

3. What limits the benchmark's performance?
There are several potential bottlenecks in SPECFEM3D.

A. CPU performance — Compute bound
Every MPI rank performs mathematical calculations for its assigned elements at every time step.

Faster processors, better vectorisation and compiler optimisations can reduce the time required for these calculations.

Increasing the mesh resolution increases the amount of work each processor must perform.

B. Memory bandwidth — Memory bound
The simulation constantly accesses and updates information such as ground displacement, velocity, acceleration and material properties.

Even if the CPU is extremely fast, it cannot perform calculations efficiently if it is waiting for data from RAM.


Memory capacity and memory bandwidth are different:

Capacity: how much data RAM can hold.

Bandwidth: how quickly data can move between RAM and the processor.

More RAM does not necessarily make the simulation faster.

C. MPI communication — Communication bound
Each MPI rank needs information from neighbouring regions because seismic waves travel across the boundaries of those regions.


Communication between separate physical nodes is generally more expensive than communication within the same node.

Adding more MPI ranks can eventually make performance worse because the communication overhead becomes too large relative to the amount of computation performed by each rank.

This is why simply increasing the number of MPI processes does not guarantee better performance.

D. Storage — I/O bound
SPECFEM3D reads input files and writes simulation databases, seismograms and visualisation data.

Parallel HDF5 helps manage scientific data access across MPI processes.

Slow storage can increase the time spent reading and writing data, particularly during database generation and output-heavy simulations.

E. Numerical stability — The CFL condition
This is a mathematical limitation rather than a hardware bottleneck.

The simulation advances through time in small increments called time steps, 
Δ
t
Δt.

If the time step is too large relative to the element size and wave velocity, the numerical solution can become unstable.

A simplified representation of the condition is:

Δ
t
≤
C
h
v
Δt≤C 
v
h
​
 
Where:

h
h is the characteristic element size.

v
v is the wave propagation velocity.

C
C is a stability-dependent constant.

Smaller elements generally require smaller time steps.

Our heavy simulation reported:

Maximum suggested timestep
0.0036 s
Actual timestep
0.00275 s
0
76.4% of suggested limit
0.0036 s
Our timestep was below the reported stability limit.

What was our actual bottleneck? We did not conduct hardware profiling to establish whether CPU computation, memory bandwidth or MPI communication was dominant. These are potential bottlenecks, not experimentally confirmed ones.

4. What problems did we encounter?
We encountered two major technical problems.

Problem 1 — HDF5 compatibility
SPECFEM3D v4.1.1 contained a bug in how it created integer attributes in HDF5 files.

An attribute is essentially additional information stored alongside scientific data.

For example:

Attribute name: count_def_mat
Attribute value: 5
Datatype: Integer
The software incorrectly attempted to resize the integer datatype according to the length of the attribute's name.

The name count_def_mat contains 13 characters, but that has nothing to do with how much memory an integer requires.

Incorrect implementation

Integer resized to 13 bytes

HDF5 rejected the datatype.

Correct implementation

Native 4-byte integer

HDF5 accepted the datatype.

This prevented the affected HDF5 data from being written correctly.

Problem 2 — ParaView rendering failure
After the baseline simulation completed successfully, we attempted to generate the required animation.

However, ParaView could not initialise OpenGL.

The errors involved:

Component

Purpose

OpenGL

Graphics rendering interface

GLX

Connects OpenGL to the X Window System

EGL

Provides graphics context management, including headless rendering options

OSMesa

Off-screen software rendering interface

Xvfb

Provides a virtual display

Our cluster was headless, meaning it did not have a conventional graphical desktop environment.

Although Xvfb provided a virtual display, it did not provide the actual OpenGL rendering implementation that ParaView needed.

5. How did we fix those problems and why?
Fix 1 — Backporting the HDF5 patch
An independent Fortran test was used during package development to isolate the HDF5 problem.

The test established that creating a native integer datatype worked, but incorrectly resizing it caused the failure.

An existing upstream patch was then backported to our required SPECFEM3D version.

Backporting means taking a fix from a newer version of software and applying it to an older version.

We removed the incorrect datatype resizing operation rather than changing the simulation algorithm or downgrading the entire HDF5 environment.

This approach was preferable because it:

Preserved the required SPECFEM3D version.

Preserved the prescribed scientific inputs.

Retained our existing dependency environment.

Addressed the specific cause of the failure.

Allowed the fix to be reproduced through Nix.

The team validated the patch using baseline mesher tests at 6, 32 and 48 MPI ranks, a heavy mesher test at 48 ranks and a shortened 200-step simulation.

Fix 2 — Mesa and llvmpipe
We created a temporary Nix shell containing Mesa, which provided the missing OpenGL implementation.

Mesa's llvmpipe renderer allowed us to render graphics using the CPU instead of requiring a GPU.


Simplified visualisation pipeline after resolving the rendering issue.
Before attempting to render the animation again, we used:

glxinfo -B

This confirmed that OpenGL was functional and llvmpipe was available.

We then successfully generated the 77-frame animation.

Why use a temporary Nix shell?
We could have modified the cluster's permanent operating system configuration to install graphics dependencies.

However, that could have introduced unnecessary changes affecting other benchmarks.

The temporary Nix shell allowed us to solve the rendering problem without rebuilding the operating system, rebooting the cluster or changing the existing solver environment.

6. Understanding our results
Baseline solver runtime
502.745 s
8 minutes 23 seconds
Heavy solver runtime
1566.375 s
26 minutes 6 seconds
Mean computation time per timestep
Baseline

64.68 ms

Heavy

258.71 ms

Approximately four times more computation time per timestep.
We doubled the horizontal mesh resolution in both directions:

2
×
2
=
4
2×2=4
The number of horizontal elements increased fourfold, and the measured average time per timestep also increased approximately fourfold.

However, the total solver runtime only increased by approximately 3.12 times, partly because the heavy simulation had fewer time steps.

This is an interesting performance observation, although it is not proof of linear computational complexity because other mesh and simulation parameters also changed.

7. Practice questions for the judges
Try answering each question yourself before revealing the answer.

Revision flashcards

0/14 revealed

1. What does SPECFEM3D do?


2. Why did you use 48 MPI ranks?


3. Why did you choose a 6 × 8 decomposition?


4. Why did you choose GNU instead of Intel?


5. What is parallel HDF5?


6. What was the HDF5 bug?


7. Did your patch change the scientific results?


8. Why did ParaView fail?


9. How did you fix ParaView?


10. Why use srun instead of mpirun?


11. Would doubling the MPI ranks double performance?


12. What would you optimise given more time?


13. Why does the heavy simulation use a smaller timestep?


14. What was your main performance observation?

The most important distinction to remember during judging is the difference between what we measured, what we validated and what we theoretically expect. You can confidently justify your engineering decisions without claiming that every configuration was proven optimal.

give me a summary of what the baseline is and what heavy is and a small recap on what we did so I know what to say in an interview
start with something like " we had baseline where we ..."
And about that hdf5 patch and bug Idk how to describe it still
I need to know how to explain it in simpler terms
Here's how I'd explain it in an interview. Keep it conversational; you don't need to sound like you're reading a technical manual.

1. Baseline vs Heavy
Baseline:

"We had a baseline simulation where we simulated seismic wave propagation using a relatively smaller computational mesh. It had 144 × 96 horizontal elements and ran for 7,700 time steps, with a timestep of 0.0055 seconds.

We used this as our reference simulation to establish that our software, MPI configuration and cluster environment were working correctly."

Heavy:

"We then had a heavy simulation, which was designed to be more computationally demanding. We doubled the mesh resolution in both horizontal directions, from 144 × 96 to 288 × 192.

This gave us four times as many horizontal elements. We also reduced the timestep to 0.00275 seconds and ran for 6,000 time steps.

Both simulations used 48 MPI ranks distributed across three nodes, with a 6 × 8 spatial decomposition."

2. What did we actually do?
"We used the GNU toolchain, Open MPI and parallel HDF5, with Nix to manage our software dependencies.

We used Slurm's srun instead of launching processes directly with mpirun, allowing Slurm to manage resource allocation, process placement and execution across the three nodes.

We first tested our configuration and validated MPI execution and HDF5 compatibility before running the full baseline and heavy simulations.

We also encountered an HDF5 compatibility issue, which we fixed using a patch, and a ParaView rendering issue, which we resolved using Mesa and llvmpipe for software-based rendering.

Finally, we verified the simulation outputs and timings and packaged our binaries, scripts, configuration files, results and visualisation into our submission."

3. The HDF5 bug and patch — explained simply
This is probably the part you want to understand best.

First, what is HDF5?

Think of HDF5 as a way of storing scientific data in an organised file.

For example, our simulation produces information about seismic wave propagation. HDF5 allows us to store that information, including metadata describing the data.

Metadata is simply information about other information.

What went wrong?
SPECFEM3D had a small bug in how it created integer metadata attributes.

Imagine we wanted to store this:

Attribute name: count_def_mat
Value: 5
Data type: Integer
The attribute name is just a label. It tells us what the value represents.

However, the original code incorrectly used the length of that label to determine the size of the integer datatype.

The problem:

An integer needs its own appropriate storage size. Its storage size should not depend on how long its name is.

HDF5 rejected the incorrectly configured datatype.

What did the patch do?
The patch corrected that datatype creation process.

Instead of incorrectly resizing the integer datatype based on the attribute name, it allowed the code to use the appropriate native integer datatype.

Think of it like this:

Imagine you have a box that can hold an integer.

The label on the box says count_def_mat.

The integer inside is 5.

The label has 13 characters.

The bug was essentially treating the label's length as the required storage size for the integer.

The patch corrected that mistake.

How to explain it to the judges
You can say:

"We encountered an HDF5 compatibility issue in SPECFEM3D. The problem was in how the software created integer attributes in HDF5 files. It incorrectly tried to resize the integer datatype based on the length of the attribute name, which HDF5 rejected.

We investigated the issue, identified the incorrect datatype resizing operation and applied an upstream patch to correct it. This allowed us to retain our existing software versions and dependency environment rather than having to downgrade or replace HDF5."

4. Results worth remembering
Metric

Baseline

Heavy

Solver runtime

502.745 s

1566.375 s

Total runtime

620.817 s

1720.242 s

Horizontal elements

13,824

55,296

Time steps

7,700

6,000

MPI ranks

48

48

Both simulations completed successfully
5. The five things to remember
If you forget everything else during the interview, remember these:

Baseline: Our reference simulation with a smaller mesh, used to validate the environment.

Heavy: A more demanding simulation with four times the horizontal mesh elements.

MPI: We distributed the computation across 48 ranks on three nodes using a 6 × 8 decomposition.

HDF5 patch: Fixed an incorrect integer datatype sizing operation that prevented HDF5 from accepting an attribute.

Mesa: Allowed ParaView to render using the CPU instead of relying on a missing GPU/OpenGL rendering backend.

One important interview tip: Don't claim that the heavy simulation was simply the baseline with more elements. We also changed the timestep, number of time steps and visualisation settings. If asked about comparing performance, acknowledge those differences.

You should be able to explain the purpose of each decision, not necessarily memorise every command we used.

