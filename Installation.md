x.maho Installation

# Require
- CMake 3.1.3 or higher
- c++ compiler with c++17


# Installation
## Linux & Mac

```bash
git clone https://github.com/forno/xmaho.git
mkdir xmaho/build
cd xmaho/build
cmake ..
make install
```

# Test

```bash
cd xmaho/build
cmake -DENABLE_TEST=ON ..
make
ctest
```