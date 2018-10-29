If a mcstas component is modified and need recompile, do the following.

Run 
```console
$ mm   # first to make sure current source is built up to date.
$ make src-for-mcstas-components   # create c++/python source files from components
$ make -j 20 wrap-mcstas-components-cmake # building
$ mm   # export
```