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