**This note is about mcstas not mcvine.**

Follow https://github.com/McStasMcXtrace/McCode/blob/master/INSTALL-McStas-2.x/Linux/src/README.md
* Download mcstas and expand
* run 
```
  $ module swap PrgEnv-${PE_ENV,,} PrgEnv-gnu
  $ cd mcstas-2.7-src
  $ cmake -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/freebsd64.cmake -Denable_mcstas=1 -DCMAKE_INSTALL_PREFIX=~/software
  $ make -j5
  $ make install
  $ cd ../mcstas-comps-2.7-src
  $ cmake -DCMAKE_INSTALL_PREFIX=~/software
  $ make -j5
  $ make install
  
```