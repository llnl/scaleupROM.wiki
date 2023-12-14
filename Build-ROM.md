By "building ROM", we here refer to the Galerkin projection of the governing equation onto the ROM basis subspace that are obtained from training ROM stage. This is specified in the input file as `main/mode`,
```
main:
  mode: build_rom
  use_rom: true
  solver: poisson
```
Note that we need to turn on `main/use_rom` for this mode.