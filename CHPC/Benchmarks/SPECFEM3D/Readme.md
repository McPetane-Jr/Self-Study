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
