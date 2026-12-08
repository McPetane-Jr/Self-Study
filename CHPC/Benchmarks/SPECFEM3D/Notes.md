# SPECFEM3D - BENCHMARK
---

This benchmark simulates seismic waves propagation through a 3D model of earth.
This benchmark recreates an Earthquake that happend in 2014, called the Orkey Earthquake.

---
The software has 3 executables that have to run sequentially, namely, `Data/`, `xmeshfem3D` and `xgenerate_databases` to produce the `Output`

```mermaid
flowchart TD
    A["<b>DATA/</b><br/>Earthquake source, seismic stations, mesh and simulation parameters"]
    B["<b>1. xmeshfem3D</b><br/>Generates the computational mesh and divides the domain between MPI processes."]
    C["<b>2. xgenerate_databases</b><br/>Generates the numerical databases and calculates material properties."]
    D["<b>3. xspecfem3D</b><br/>Performs the actual earthquake simulation."]
    E["<b>OUTPUT_FILES/</b><br/>Seismograms, wavefield snapshots, shakemaps and execution logs"]

    A --> B --> C --> D --> E

    style A fill:#181818,stroke:#2e2e2e,color:#fff
    style B fill:#1e1e1e,stroke:#333,color:#fff
    style C fill:#1e1e1e,stroke:#333,color:#fff
    style D fill:#1e1e1e,stroke:#333,color:#fff
    style E fill:#262626,stroke:#333,color:#fff
```

---

## While ECSim runs:

| My laptop | cluster |
| --- | --- |
| Understand Config files | Production nix build |
| Compile a practise grid | Baseline Simulation |
| Learn execution Pipeline | MPI perfomance tunig |
| Prep submition documentation | Heavy simulation |
| Install and learn paraview | Generate output datasets |

---

## Inspecting what we already have (my pc):

1. os
2. hardware
3. benchmarks
4. depenencies

---

## Proposed MPI Configurations

Since the cluster has 16 core per node and 3 nodes we got 48 cores

The baseline mesh has horizontal dimensions of 144 × 96 elements. This gives us several candidate MPI decompositions.

| MPI | ranks	| NPROC_XI	| NPROC_ETA	| Nodes at 16 ranks/node |
| --- | --- | --- | --- | --- |
| 4	| 2 |2 | 1 | (partial) |
| 8	| 4 |2 | 1 | (partial) |
| 16 | 4 | 4 | 1 |
| 32 | 8 |4 | 2 |
| 48 | 8 |6 | 3 |

These are candidate configurations based on horizontal mesh divisibility, not yet validated against all SPECFEM3D meshing constraints.

## Questions to air out

```
Chat previously mentioned "Your team previously completed a 200-step test using 48 MPI ranks, including mesh generation, database generation, simulation and MP4 rendering.

The Intel version was approximately 10% faster in that practice test."

but then later said "your team has already packaged SPECFEM3D and developed an automated benchmark runner."
```

```
3. Important: organiser approval
Your team's SPECFEM3D package includes a one-line upstream HDF5 bug fix.

Without this fix, the mesher crashes when creating an HDF5 integer attribute. According to your team's documentation, the fix does not change the numerical algorithm or simulation inputs.

However, the documentation indicates that organiser approval is still outstanding. Ask your teammate whether this has since been approved.
```

## Workflow

1. Checked that the results management tool's available:
2. Check that all three nodes can access the installed runner and shared working directory:
3. Prepared the environment:
4. Obtained Slurm allocation:

## Bugs
### HDF5

2. **Understanding the HDF5 issue for the judges**
Now that the simulation is running, we can cover the technical issue.

**What is HDF5?**
HDF5 stands for Hierarchical Data Format version 5.

Scientific simulations produce enormous amounts of structured numerical data. Rather than storing everything in ordinary text files, HDF5 provides an efficient binary format that supports:
- Multidimensional numerical arrays.
- Metadata describing the stored data.
- Large datasets.
- Parallel reading and writing through MPI.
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


4 bytes · 32-bit integerIncorrect resized representation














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
- The seismic wave equations.
- The numerical solver.
- The mesh resolution.
- The simulation time step.
- The physical input parameters.
- The MPI decomposition.
It corrects how an integer metadata attribute is stored.

That is why the team considers it a compatibility fix rather than a numerical optimisation.
3. How to explain it to the judges
If they ask why you modified the source code, you could say:
We encountered a compatibility issue between SPECFEM3D v4.1.1 and parallel HDF5 1.14.6. The application incorrectly resized a native integer datatype based on the length of its attribute name, causing HDF5 to reject the attribute during mesh generation.

We identified an existing upstream fix and backported it to the required version. The modification only corrects the HDF5 metadata-writing routine and does not change the numerical solver or benchmark inputs. We have retained the exact patch and documented it for transparency.

4. Updated issue log
Issue	Status
001 — HDF5 datatype incompatibility	Technically resolved; organiser approval pending
002 — Unsupported Slurm --no-requeue option	Resolved and verified
Three-node task distribution	Verified
Mesh generation	Completed
Database generation	Completed
Full baseline simulation	Running

The successful mesh generation on the physical cluster provides further evidence that the HDF5 fix works. However, it does not independently establish numerical equivalence or organiser acceptance.

### Visualization error
What caused the visualisation failure?
ParaView uses VTK (Visualization Toolkit), which requires OpenGL to render the simulation.

Your head node attempted three rendering mechanisms:
Rendering mechanism	Purpose	Result
GLX	OpenGL through an X11 display	Failed
EGL	Rendering without a conventional desktop	Failed
OSMesa	CPU-based off-screen rendering	Library missing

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

#### Fix Appempt 1:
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
Field	Finding
Virtual display	Xvfb already provided
System OpenGL driver directory	Missing
Mesa rendering libraries	Not found during initial search
ParaView version	6.0.1
Proposed fix	Temporary Mesa software-rendering environment
Permanent system changes	None
Simulation rerun required	No
Status	Fix pending verification

If the Nix command starts a substantial compilation rather than downloading cached packages, stop it with Ctrl+C. We can switch to local Windows rendering instead.

We should not spend excessive time resolving graphics dependencies when the simulation data itself is already complete and intact.



## Bound
For SPECFEM3D, the benchmark assesses how well your HPC cluster performs large-scale 3D seismic wave simulations.

More specifically, it evaluates:
1. Computational performance: How quickly CPUs perform the mathematical calculations.
2. Parallel processing: How effectively work is distributed across multiple CPU cores and compute nodes.
3. MPI communication: How efficiently the nodes exchange information during the simulation.
4. Memory performance: How efficiently the system accesses and processes simulation data.
5. Scalability: Whether performance improves when you allocate more computing resources.
What does this mean practically?
Imagine we simulate seismic waves travelling through the Earth.
- Compute 1 processes one portion of the simulation.
- Compute 2 processes another portion.
- Both communicate through MPI.
- The cluster combines their work to complete the simulation.
We assess how efficiently the cluster completes that workload.

The main distinction: HPL focuses on raw mathematical computing performance, whereas SPECFEM3D tests performance using a real scientific application.