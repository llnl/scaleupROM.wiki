The `main` category in the input file specifies the mode of `main` and the type of the solver. For example, `examples/poisson/poisson.yml` specifies,
```
main:
  mode: single_run
  use_rom: false
  solver: poisson
```
that (1) it is `single_run` mode, (2) FOM simulation will be run, and (3) Poisson equation will be solved.

At `single_run` mode, the equation will be solved on a particular right-hand side function and boundary condition set by the parameterized problem. In `examples/poisson/poisson.yml`, the type of the parameterized problem is set as:
```
parameterized_problem:
  name: poisson0
```
There are a variety of parameterized problems defined for each physics solver, which can be found in the source code [include/parameterized_problem.hpp](https://github.com/LLNL/scaleupROM/blob/main/include/parameterized_problem.hpp).

The parameters for each parameterized problem can be set under `single_run/[the name of parameterized problem]`. For example of `examples/poisson/poisson.yml`, as we have seen above,
```
single_run:
  poisson0:
    k: 2.5
```