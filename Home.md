2019-05
Public cori installs of ascent:

 /project/projectdirs/alpine/software/ascent/gnu/7.3.0/ascent-install/

```
module switch PrgEnv-intel PrgEnv-gnu
export CRAYPE_LINK_TYPE=dynamic
```




Notes:

Check BLT
`git log --patch develop -- src/blt/`



How to build on LLNL Sierra with xlc:
```
python scripts/uberenv/uberenv.py --install --pull  --spec="%xl@coral~shared+cuda~python~openmp~fortran ^cmake~openssl~ncurses ^conduit~fortran"
```

How to build on NERSC Cori with intel:
```
python scripts/uberenv/uberenv.py --install --pull --spec="%intel~python+mfem ^cmake~openssl~ncurses" --spack-config-dir scripts/uberenv/spack_configs/nersc/cori/
```

How to build on NERSC Cori with gcc+ python:
```
python scripts/uberenv/uberenv.py --install --pull --spec="%gcc ^py-numpy~blas~lapack ^cmake~openssl~ncurses" --spack-config-dir scripts/uberenv/spack_configs/nersc/cori/
```
How to build on Theta with gcc:

``` 
module load cce (for some reason the cray modules behave poorly https://github.com/spack/spack/issues/3153)
module load craype/2.5.15
#build your own cmake/3.9.6
export CRAYPE_LINK_TYPE=dynamic

```
