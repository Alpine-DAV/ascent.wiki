```
git clone --recursive git@github.com:Alpine-DAV/PeleLM.git
cd PeleLM
git checkout ascent
cd ..

git clone git@github.com:Alpine-DAV/IAMR.git
cd IAMR
git checkout ascent
cd ..

git clone https://github.com/Alpine-DAV/amrex.git
cd amrex
git checkout ascent
cd ..
git clone https://github.com/AMReX-Combustion/PelePhysics.git
```

PelePhysics needs sundials
```
cd PelePhysics/ThirdParty
make USE_MPI=TRUE AMREX_HOME=../../amrex
cd ../..

cd PeleLM/Exec/RegTests/FlameSheet
```

Next you will need to edit the make file to point at your ascent install on line 39.

Ascent is hooked into the same path as the checkpoint calls, so it will execute at the same frequency.

Running:
```
jsrun -n 1 ./PeleLM2d.gnu.DEBUG.MPI.ex inputs.2d-regt
```