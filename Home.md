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
