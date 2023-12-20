# yaml-cpp
```
cd /move/to/your/preferred/installation/directory
git clone https://github.com/jbeder/yaml-cpp.git
mkdir -p ./yaml-cpp/lib && cd ./yaml-cpp/lib
cmake .. -DYAML_BUILD_SHARED_LIBS=on && make && sudo make install
```