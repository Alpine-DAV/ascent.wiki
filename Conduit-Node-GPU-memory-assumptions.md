If there is a blueprint data set backed by GPU memory:
* Only leaf arrays and mcarrays will be on the GPU
* Data like field association strings, uniform dims, and domain ids will be on the CPU