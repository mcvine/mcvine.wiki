**This note is about mcstas not mcvine.**

**This recipe was found by Dr. Serena Chen and Dr. Uli Wildgruber**

# Install

Follow https://github.com/McStasMcXtrace/McCode/blob/master/INSTALL-McStas-2.x/Linux/src/README.md
* Download mcstas and expand
* run 
```
  module swap PrgEnv-${PE_ENV,,} PrgEnv-gnu
  cd mcstas-2.7-src
  cmake -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/freebsd64.cmake -Denable_mcstas=1 -DCMAKE_INSTALL_PREFIX=~/software
  make -j5
  make install
  cd ../mcstas-comps-2.7-src
  cmake -DCMAKE_INSTALL_PREFIX=~/software
  make -j5
  make install
```

# Compile
```
module clear
module load impi/2020
module load gcc/8.3.0
module load mpich/3.3.1-debug
module load /global/homes/j/jiaolin/software/mcstas/2.7/module
mcstas -t -o test.c test.instr
mpicc -O2 -lm  -DUSE_MPI -o test test.c
```

# Run

Job script
```
#!/bin/bash
#SBATCH --qos=debug
#SBATCH --time=30
#SBATCH --nodes=1
#SBATCH --tasks-per-node=32
#SBATCH --constraint=haswell

module load impi/2020
module load gcc/8.3.0
module load mpich/3.3.1-debug
module load /global/homes/j/jiaolin/software/mcstas/2.7/module

srun -n 30 ./test -n 1e9