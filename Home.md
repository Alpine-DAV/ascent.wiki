Notes:


How to build on LLNL Sierra with xlc:
```
python scripts/uberenv/uberenv.py --pull  --install --spec="%xl@coral~shared+cuda~python~openmp~fortran ^cmake~openssl~ncurses ^conduit~fortran"
```

How to build on NERSC Cori with intel:
```
python scripts/uberenv/uberenv.py --install --spec="%intel~python+mfem ^cmake~openssl~ncurses" --spack-config-dir scripts/uberenv/spack_configs/nersc/cori/
```

Avoid building blas for numpy:
```
^py-numpy~blas~lapack
```