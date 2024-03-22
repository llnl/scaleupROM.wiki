> # TL;DR
> This example demonstrates how to create component-wise ROM from multiple snapshots of a small FOM.
> Predictions are then made on a larger FOM configuration.
> We plot the correlation between relative error, speedup and the number of bases for the ROM.
> The full code is provided at the end of the page.


# Setup

## Large FOM

```
# Generate large FOM config
n=8
python3 utils/python/linelast_comp.py lattice_cantilever $n $n

## Copy FOM config to examples directory
rm examples/linelast/config/linelast.lattice.h5
cp linelast.lattice.h5 examples/linelast/config

## Copy FOM config to build directory
rm build/examples/linelast/config/linelast.lattice.h5
cp linelast.lattice.h5 build/examples/linelast/config

rm linelast.lattice.h5

```

# Small FOM sampling
```
# Subcomponent sampling

# Create configs for componentwise training
python3 utils/python/linelast_cwtrain.py cwtrain_1x1

# Copy to examples and build folders
for i in {0..3}
do
    rm examples/linelast/config/linelast.comp_train$i.h5
    cp linelast.comp_train$i.h5 examples/linelast/config

    rm build/examples/linelast/config/linelast.comp_train$i.h5
    cp linelast.comp_train$i.h5 build/examples/linelast/config

    rm linelast.comp_train$i.h5
done

cd build/examples/linelast

# Sample generation
n_samp=100
for i in {0..3}
do
    ../../bin/main -i linelast.comp_train.yml -f main/mode=sample_generation:mesh/component-wise/global_config="config/linelast.comp_train$i.h5":sample_generation/file_path/prefix="linelast_cwtrain$i":sample_generation/random_sample_generator/number_of_samples=$n_samp
done

# Rename samples to fit format
for i in {0..3}
do
    echo "Rename $i"
    mv linelast_cwtrain$i\_sample_joint2D_snapshot.000000 linelast_cwtrain_sample_joint2D_snapshot$i\.000000
    mv linelast_cwtrain$i\_sample_rod2D_H_snapshot.000000 linelast_cwtrain_sample_rod2D_H_snapshot$i\.000000
    mv linelast_cwtrain$i\_sample_rod2D_V_snapshot.000000 linelast_cwtrain_sample_rod2D_V_snapshot$i\.000000
done

```
# Individual component sampling
```
# Individual sampling
python3 utils/python/linelast_cwtrain.py cwtrain_mesh build/examples/linelast/meshes

cd build/examples/linelast
n_samp=600

for i in {0..3}
do
    echo "Training $i"
    ../../bin/main -i linelast.comp_train.yml -f main/mode=sample_generation:sample_generation/file_path/prefix="linelast_cwtrain_joint2D_$i":mesh/filename="meshes/joint2D_$i.mesh":sample_generation/random_sample_generator/number_of_samples=$n_samp:mesh/type=submesh

     ../../bin/main -i linelast.comp_train.yml -f main/mode=sample_generation:sample_generation/file_path/prefix="linelast_cwtrain_rod2D_H_$i":mesh/filename="meshes/rod2D_H_$i.mesh":sample_generation/random_sample_generator/number_of_samples=$n_samp:mesh/type=submesh

     ../../bin/main -i linelast.comp_train.yml -f main/mode=sample_generation:sample_generation/file_path/prefix="linelast_cwtrain_rod2D_V_$i":mesh/filename="meshes/rod2D_V_$i.mesh":sample_generation/random_sample_generator/number_of_samples=$n_samp:mesh/type=submesh

done

for i in {0..3}
do
    echo "Rename $i"
    mv linelast_cwtrain_joint2D_$i\_sample_comp0_snapshot.000000 linelast_cwtrain_sample_joint2D_snapshot$i\.000000
    mv linelast_cwtrain_rod2D_H_$i\_sample_comp0_snapshot.000000 linelast_cwtrain_sample_rod2D_H_snapshot$i\.000000
    mv linelast_cwtrain_rod2D_V_$i\_sample_comp0_snapshot.000000 linelast_cwtrain_sample_rod2D_V_snapshot$i\.000000
done
```

```

# Train ROM
../../bin/main -i linelast.comp_train.yml -f main/mode=train_rom:basis/tags/0/snapshot_format/maximum=3:basis/tags/1/snapshot_format/maximum=3:basis/tags/2/snapshot_format/maximum=3

```

```

# Run basis scaling
mkdir basis_scaling

for n in 2 4 6 8 10 12 16 20 24 28 32 40 48 56 64 72 80 88 96 104 112 120 128
do
    nn=$((4*$n))
    echo "Prediction $n"
    # Building ROM
    ../../bin/main -i linelast.comp_train.yml -f main/mode=build_rom:main/use_rom=true:basis/tags/0/number_of_basis=$n:basis/tags/1/number_of_basis=$nn:basis/tags/2/number_of_basis=$nn

    # Single run with larger FOM configuration
    ../../bin/main -i linelast.comp_train.yml -f main/use_rom=true:mesh/component-wise/global_config="config/linelast.lattice.h5":parameterized_problem/name="linelast_disp_lattice":single_run/linelast_disp_lattice/rdisp_f=1.0:basis/tags/0/number_of_basis=$n:basis/tags/1/number_of_basis=$nn:basis/tags/2/number_of_basis=$nn -o "basis_scaling/comparison$n.h5"
done

# Plot results
python3 ../../../utils/python/linelast_cwtrain.py bscale basis_scaling scaling.png
```

# Full program with small FOM sampling
```
# Generate large FOM config
n=8
python3 utils/python/linelast_comp.py lattice_cantilever $n $n

## Copy FOM config to examples directory
rm examples/linelast/config/linelast.lattice.h5
cp linelast.lattice.h5 examples/linelast/config

## Copy FOM config to build directory
rm build/examples/linelast/config/linelast.lattice.h5
cp linelast.lattice.h5 build/examples/linelast/config

rm linelast.lattice.h5

# Subcomponent sampling

# Create configs for componentwise training
python3 utils/python/linelast_cwtrain.py cwtrain_1x1

# Copy to examples and build folders
for i in {0..3}
do
    rm examples/linelast/config/linelast.comp_train$i.h5
    cp linelast.comp_train$i.h5 examples/linelast/config

    rm build/examples/linelast/config/linelast.comp_train$i.h5
    cp linelast.comp_train$i.h5 build/examples/linelast/config

    rm linelast.comp_train$i.h5
done

cd build/examples/linelast

# Sample generation
n_samp=100
for i in {0..3}
do
    ../../bin/main -i linelast.comp_train.yml -f main/mode=sample_generation:mesh/component-wise/global_config="config/linelast.comp_train$i.h5":sample_generation/file_path/prefix="linelast_cwtrain$i":sample_generation/random_sample_generator/number_of_samples=$n_samp
done

# Rename samples to fit format
for i in {0..3}
do
    echo "Rename $i"
    mv linelast_cwtrain$i\_sample_joint2D_snapshot.000000 linelast_cwtrain_sample_joint2D_snapshot$i\.000000
    mv linelast_cwtrain$i\_sample_rod2D_H_snapshot.000000 linelast_cwtrain_sample_rod2D_H_snapshot$i\.000000
    mv linelast_cwtrain$i\_sample_rod2D_V_snapshot.000000 linelast_cwtrain_sample_rod2D_V_snapshot$i\.000000
done

# Train ROM
../../bin/main -i linelast.comp_train.yml -f main/mode=train_rom:basis/tags/0/snapshot_format/maximum=3:basis/tags/1/snapshot_format/maximum=3:basis/tags/2/snapshot_format/maximum=3

# Run basis scaling
mkdir basis_scaling

for n in 2 4 6 8 10 12 16 20 24 28 32 40 48 56 64 72 80 88 96 104 112 120 128
do
    nn=$((4*$n))
    echo "Prediction $n"
    # Building ROM
    ../../bin/main -i linelast.comp_train.yml -f main/mode=build_rom:main/use_rom=true:basis/tags/0/number_of_basis=$n:basis/tags/1/number_of_basis=$nn:basis/tags/2/number_of_basis=$nn

    # Single run with larger FOM configuration
    ../../bin/main -i linelast.comp_train.yml -f main/use_rom=true:mesh/component-wise/global_config="config/linelast.lattice.h5":parameterized_problem/name="linelast_disp_lattice":single_run/linelast_disp_lattice/rdisp_f=1.0:basis/tags/0/number_of_basis=$n:basis/tags/1/number_of_basis=$nn:basis/tags/2/number_of_basis=$nn -o "basis_scaling/comparison$n.h5"
done

# Plot results
python3 ../../../utils/python/linelast_cwtrain.py bscale basis_scaling scaling.png
```