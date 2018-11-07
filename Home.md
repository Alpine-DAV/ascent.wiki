Notes:


How to build on LLNL Sierra with xlc:
```
python scripts/uberenv/uberenv.py --pull  --install --spec="%xl@coral~shared+cuda~python~openmp~fortran ^cmake~openssl~ncurses ^conduit~fortran"
```


How to build on NERSC Cori with gcc:
```
python scripts/uberenv/uberenv.py --install --spec="%gcc~shared~python ^cmake~openssl~ncurses" --spack-config-dir scripts/uberenv/spack_configs/cori/
```