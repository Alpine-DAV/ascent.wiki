cmake cuda device link setup fails b/c it needs -fPIC
```
/usr/bin/ld: CMakeFiles/rover.dir/cmake_device_link.o: relocation R_X86_64_32 against `.bss' can not be used when making a shared object; recompile with -fPIC`
/usr/bin/ld: final link failed: Nonrepresentable section on output
```

this may help
https://github.com/colmap/colmap/issues/186
