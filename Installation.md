x.maho Installation

# Installation
## Require
- CMake 3.1.3 or higher

## Linux & Mac

```bash
git clone https://github.com/forno/xmaho.git
mkdir xmaho/build
cd xmaho/build
cmake ..
sudo make install
```

# Test
## Require
- CMake 3.8.2 or higher
- c++ compiler with c++17

```bash
cd xmaho/build
cmake -DENABLE_TEST=ON ..
make
ctest
```