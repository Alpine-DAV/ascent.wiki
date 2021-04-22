```
ml cuda/10.1.168 
ml gcc/6.4.0
ml cmake/3.14.2
git clone --recursive https://github.com/Alpine-DAV/ascent.git
cd ascent
git checkout genten
python scripts/uberenv/uberenv.py --spack-config-dir=./scripts/uberenv/spack_configs/olcf/summit_openmp/ --spec="+genten~vtkh~python~openmp ^conduit@0.7.1~python"
mkdir build
mkdir install
cd build 
cmake -C ../uberenv_libs/login1-linux-rhel7-power9le-gcc@6.4.0-ascent.cmake ../src/ -DCMAKE_INSTALL_PREFIX=path_to_install
make install
cd ../..

```