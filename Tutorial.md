# Main driver
`bin/main` is the main executable that handles the entire workflow from sample generation to ROM prediction.

## YAML input file
`bin/main` mainly takes the options from a YAML-based input file. One example of running a full order model (FOM) single prediction of Poisson equation can be found in `examples/poisson`. From the built directory,
```
cd examples/poisson
../../bin/main -i poisson.yml
```
In essence, this reads a mesh file `meshes/test.2x2.mesh`, refines it 5 times, and solves FOM Poisson equation with a right-hand side and a boundary condition defined as:
$$-\nabla^2 u = \sin2\pi\left(kx + ky + kz + \theta\right)$$
$$u = 0 \qquad \text{on } \partial D$$
$$k = 2.5, \quad \theta = 0$$