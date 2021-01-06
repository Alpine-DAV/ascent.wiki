```
git clone --recursive git@github.com:Alpine-DAV/PeleLM.git
cd PeleLM
git checkout ascent
cd ..

git clone git@github.com:Alpine-DAV/IAMR.git
cd IAMR
git checkout ascent
cd ..

git clone https://github.com/AMReX-Codes/amrex.git
git clone https://github.com/AMReX-Combustion/PelePhysics.git
```

PelePhysics needs sundials
```
cd PelePhysics/ThirdParty
make USE_MPI=TRUE AMREX_HOME=../../amrex
```