# 1. What is the benchmark?

```text
It's a simulation software that sumulates how seimic waves propergate through a #D geometrical space.

This benchmark simulates the 2014 Orkney Earthquake.

The software takes information about:
- The location of the Earthquake 
- The geometry of the Earth
- The Material in that region
- Locations of the seismic recordings 
- etc

Then it uses that data to numerically solve equations to describe how the seismic propergates through that space

That area where the wave propergates is too complicated so small area elements are used during these computations ( **The Mesh** )

```

# 2.  What were our 2 simulations

| Parameter	Baseline	Heavy |
| --- |
| Horizontal mesh resolution	144 × 96	288 × 192 |
| Horizontal elements	13,824	55,296 |
| Time steps	7,700	6,000 |
| Time step size	0.0055 s	0.00275 s |
| MPI ranks	48	48 |
| Surface animation	Enabled	Disabled |

The heavy benchmark is more computationally demanding because it uses a finer mesh, meaning there are more elements to calculate at every time step.

# 3. How we ran the Benchmark


