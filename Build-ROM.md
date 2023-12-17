> # TL;DR
> In this section of the tutorial, we run the following commands:
> ```
> cd examples/poisson
> ../../bin/main -i poisson.sample.yml
> ../../bin/main -i poisson.train.yml
> ../../bin/main -i poisson.build.yml
> ```

By "building ROM", we here refer to the Galerkin projection of the governing equation onto the ROM basis subspace that are obtained from training ROM stage. This is specified in the input file as `main/mode`,
```
main:
  mode: build_rom
  use_rom: true
  solver: poisson
```
Note that we need to turn on `main/use_rom` for this mode. Just as for `train_rom` mode, `build_rom` mode requires the list of basis tags in the input file.

In order to generate samples and perform POD over snapshots, we run the following commands (same as the previous sections of the tutorial):
```
cd examples/poisson
../../bin/main -i poisson.sample.yml
../../bin/main -i poisson.train.yml
```

Now, to build the projected ROM operator, we run the following command:
```
../../bin/main -i poisson.build.yml
```
which will return the output as below:

<img width="40%" alt="Screenshot 2023-12-17 at 3 16 32 PM" src="https://github.com/LLNL/scaleupROM/assets/16692800/be9ed3ff-135b-4e72-b097-fecadb50e19e">

# Saving ROM operator at different levels
The command above will save the ROM operator into a hdf5 file named `rom_oper.h5`. Related input options for saving ROM operator are specified as `model_reduction/save_operator`. In the example of `examples/poisson/poisson.build.yml`,
```
model_reduction:
  save_operator:
    level: global
    prefix: rom_oper
```
There are mainly two input options for saving ROM operator:
- `model_reduction/save_operator/prefix`: the filename of the ROM operator. The extension `.h5` will be added to the filename.
- `model_reduction/save_operator/level`: the level of ROM operator that will be saved. There are two different levels:
  - `global`: the projection of the global, large-scale system matrix operator.
  - `component`: the projection of the interior/boundary/interface matrix operators of the reference components.

The difference between `global` and `component` is that the `global` level requires the assembly of the global matrix operator, while the `component` level only needs the operators of the reference components. Therefore `component` level of saving operator is recommended in general.

**NOTE:** Whether `global` or `component` level, `build_rom` mode requires a global configuration file (or global mesh file) so that all required interface operators can be listed out.

# Visualization of POD basis
It is in this `build_rom` mode that we can save the visualization of the POD basis for each reference component. In `examples/poisson/poisson.build.yml`, the input option for ROM basis visualization is specified as `basis/visualization`,
```
basis:
  visualization:
    enabled: true
    prefix: "poisson0_basis"
```
When the visualization is enabled, `build_rom` saves the ParaView visualization of POD basis per each reference component.

`empty` component:

<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/ceccfe5a-c0c2-4577-bb83-b6d386ee328d">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/87a209b1-9548-45ba-9f5d-b7481ee19f94">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/9bfd82b6-26e8-43e7-8f6d-8702ab2404fa">

`square-circle` component:

<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/5dbfd6d5-0673-4cfc-a2e8-0bbc5a65d443">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/6a8d8769-38e6-4011-8c2a-1fc6cda5f68a">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/2fdd1615-6f6a-46ab-be60-cf098fb5f9e6">

`square-triangle` component:

<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/fa20c616-3b77-4101-b4fc-26f5402a924c">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/fb6d7723-51a3-4eb4-8e06-98697eddfaf3">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/d81400d5-751b-44ae-847f-1ef23bfd37c6">

`square-star` component:

<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/d0ce9d4b-4fff-44d8-8d19-e1b427b3de6b">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/029b263c-7b3b-4495-8812-d9bd751b26d1">
<img width="15%" src="https://github.com/LLNL/scaleupROM/assets/16692800/885b5a8e-2604-46a3-8b74-6508b6007914">
