# yaml-cpp
```
cd /move/to/your/preferred/installation/directory
git clone https://github.com/jbeder/yaml-cpp.git
mkdir -p ./yaml-cpp/lib && cd ./yaml-cpp/lib
cmake .. -DYAML_BUILD_SHARED_LIBS=on && make && sudo make install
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