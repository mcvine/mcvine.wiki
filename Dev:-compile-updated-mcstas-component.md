If a mcstas component is modified and need recompile, do the following.

Run 
```
$ mm
```
first to make sure current source is built up to date.

Then run the following make commands 
```
$ make src-for-mcstas-components
$ make -j 20 wrap-mcstas-components-cmake
```