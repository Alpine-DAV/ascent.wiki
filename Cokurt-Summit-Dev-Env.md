# Ascent Dependencies
I have installed the dependencies for both cuda and non-cuda versions of ascent in:
`/gpfs/alpine/world-shared/csc340/cokurt/`

The idea is to build your own version of Ascent for development and running. 
For the cokurt code, you will need to build the cuda version of Ascent.

### Cuda CMake file:
`/gpfs/alpine/world-shared/csc340/cokurt/ascent_cuda/uberenv_libs/login3-linux-rhel7-power9le-gcc@6.4.0-ascent.cmake`

### OpenMP CMake file:
`/gpfs/alpine/world-shared/csc340/cokurt/ascent_openmp/uberenv_libs/login1-linux-rhel7-power9le-gcc@6.4.0-ascent.cmake`

## Building Ascent
### Modules
```
ml cuda/10.1.168 
ml gcc/6.4.0
ml cmake/3.14.2
```

### Clone
```
git clone --recursive https://github.com/Alpine-DAV/ascent.git
cd ascent
mkdir build
cd build
cmake -C /gpfs/alpine/world-shared/csc340/cokurt/ascent_cuda/uberenv_libs/login3-linux-rhel7-power9le-gcc@6.4.0-ascent.cmake ../src
make
```



