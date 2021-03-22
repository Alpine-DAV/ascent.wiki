== zero ==
make sure to load spack bash script for your spack instance 


== setup and activate env ==
```
spack env create -d .
spack env activate .
```


== solidify and view ==
```
spack concretize 
spack find -cvl
```

== install ==
```
spack install -j 20
```

== cleanup env ==
```
spack env deactivate 
rm -rf spack.lock .spack-env/
```