# MFEM and its dependencies

## hypre
```
cd /move/to/your/preferred/installation/directory
wget -O hypre-2.28.0.tar.gz https://github.com/hypre-space/hypre/archive/v2.28.0.tar.gz
tar -zxvf hypre-2.28.0.tar.gz
mv hypre-2.28.0 hypre
cd ./hypre/src/
./configure --disable-fortran
make -j
```

## GSLIB
```
cd /move/to/your/preferred/installation/directory
wget -O gslib-1.0.7.tar.gz https://github.com/gslib/gslib/archive/v1.0.7.tar.gz
export MG=YES
tar -zxvf gslib-1.0.7.tar.gz
mv gslib-1.0.7 gslib
cd ./gslib
make CC=mpicc -j
```

## METIS/ParMETIS
```
cd /move/to/your/preferred/installation/directory
wget -O parmetis-4.0.3.tar.gz https://github.com/LLNL/libROM/raw/master/dependencies/parmetis-4.0.3.tar.gz
tar -zxvf parmetis-4.0.3.tar.gz
cd ./parmetis-4.0.3
make config
make
make install
cd ./metis
make config
make
make install
```

## MUMPS
We use [mumps](https://github.com/scivision/mumps) repository, though it has a bug in its `FindMETIS.cmake`. We have the replacement file in our repository.
```
cd /move/to/your/preferred/installation/directory
git clone https://github.com/scivision/mumps.git
cd ./mumps
git checkout v5.6.2.1
wget -O cmake/FindMETIS.cmake https://github.com/LLNL/scaleupROM/raw/install/dependencies/FindMETIS.cmake
cmake -B build -Dparmetis=YES -Dparallel=YES -DCMAKE_TLS_VERIFY=OFF
cmake --build build
cmake --install build
```

## MFEM
```
cd /move/to/your/preferred/installation/directory
git clone https://github.com/mfem/mfem.git
cd ./mfem
cmake .. -DBUILD_SHARED_LIBS=YES -DMFEM_USE_MPI=YES -DMFEM_USE_GSLIB=YES -DMFEM_USE_METIS=YES -DMFEM_USE_METIS_5=YES -DMFEM_USE_MUMPS=YES -DGSLIB_DIR="$LIB_DIR/gslib/build" -DMUMPS_DIR="$LIB_DIR/mumps/build/local"
make -j 16
ln -s . include && ln -s . lib
```


# yaml-cpp
```
cd /move/to/your/preferred/installation/directory
git clone https://github.com/jbeder/yaml-cpp.git
mkdir -p ./yaml-cpp/lib && cd ./yaml-cpp/lib
cmake .. -DYAML_BUILD_SHARED_LIBS=on
make
sudo make install
```

# GoogleTest
We use c++11 standard, which GoogleTest stopped supporting after version 1.12.1. We recommend to use the `release-1.12.1`.
```
cd /move/to/your/preferred/installation/directory
git clone https://github.com/google/googletest
cd ./googletest
git checkout tags/release-1.12.1 -b v1.12.1
mkdir ./build && cd ./build
cmake ..
make
sudo make install
```