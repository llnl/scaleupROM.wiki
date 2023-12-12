In order to run sample generation, we set the option `main/mode` to be `sample_generation` in the input file. In the example of `examples/poisson/poisson.sample.yml`,
```
main:
#mode: run_example/sample_generation/build_rom/single_run
  mode: sample_generation
  use_rom: true
  solver: poisson
```

# Specifying the list of parameters to be sampled

# Random sampling