# 2021
## Connect to NERSC. could use jupyter.nersc.org
## Install mcvine

### Install mcvine using conda
```
module load python
conda config --add channels conda-forge
conda config --add channels diffpy
conda config --add channels mantid
conda config --add channels mcvine
conda create -n mcvine-py38 python=3.8 mcvine=1.4.4
source activate mcvine-py38
module swap PrgEnv-${PE_ENV,,} PrgEnv-gnu
MPICC="cc -shared" pip install --no-binary=mpi4py mpi4py
```

## Create ~/.mantid if necessary

```$ git clone https://github.com/yxqd/dotmantid.git ~/.mantid```

## Test job script 1
```
#!/bin/bash
#testmpi.sh

#SBATCH --qos=debug
#SBATCH --time=5
#SBATCH --nodes=2
#SBATCH --tasks-per-node=32
#SBATCH --constraint=haswell

. $HOME/.use-conda-0
conda activate mcvine-py38
srun -n 2 python -c "from mpi4py import MPI; print(MPI.COMM_WORLD.Get_rank())"
```

`~/.use-conda-0` is the script to init conda at `/usr/common/software/python/3.8-anaconda-2020.11/bin/conda`

`$ sbatch test-mpi.sh`

## More examples
See https://github.com/mcvine/training/blob/master/nersc/
