# Build instructions
Currently, we are building the GenTen libs and VTK-m, and building VTK-m cannot be build on the login node (you will run out of memory). Thus, you need to build the dependencies (via the python command below) using a batch job or interactive node. To get an interactive node use this command:

```
bsub -XF -W 120 -nnodes 1 -P CSC340 -Is /bin/bash
```
When the allocation is granted, you will have 120m minute to complete the build, and as of the time of this writing (9/28/2021), it will be enough time to build vtkm. You will only have to build the dependencies once, and any changes to ascent can be compiled on the login node (with the correct modules loaded). 

```
ml cuda/11.0.2 
ml gcc/9.1.0
ml cmake/3.20.2
git clone --recursive https://github.com/Alpine-DAV/ascent.git
cd ascent
git checkout genten
python scripts/uberenv/uberenv.py --spack-config-dir=./scripts/uberenv_configs/spack_configs/configs/olcf/summit --spec="+genten"
mkdir build
mkdir install
cd build 
cmake -C ../uberenv_libs/login1-linux-rhel7-power9le-gcc@6.4.0-ascent.cmake ../src/ -DCMAKE_INSTALL_PREFIX=path_to_install
make install
cd ../..

```

Note: the cmake file in uberenv_libs will be named differently.

