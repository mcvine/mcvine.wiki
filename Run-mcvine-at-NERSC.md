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

# 2019: old. does not seem to work now
## Connect to `virtues.sns.gov`

## Install mcvine

```
$ module purge
$ module load anaconda2
$ conda config --add channels conda-forge
$ conda config --add channels diffpy
$ conda config --add channels mantid
$ conda config --add channels mcvine
$ conda create -n mcvine python=2
$ source activate mcvine
$ conda install openmpi mcvine
```

## Create ~/.mantid/instrument/Facilities.xml

```
$ mkdir -p ~/.mantid/instrument
```

Then download Facilities.xml from https://github.com/mantidproject/mantid/blob/master/instrument/Facilities.xml

# Test mpi
Submit the following script
```
#!/bin/bash

#PBS -N test_mpi4py_mcvine
#PBS -l nodes=5:ppn=36
#PBS -l walltime=0:00:10:00
#PBS -W group_list=cades-virtues
#PBS -A sns
#PBS -l qos=std
#PBS -q skylake


## main program ##

module purge
module load anaconda2
source activate mcvine
module load PE-gnu/3.0
module load openmpi

# Switch to the working directory (path of your PBS script)
cd $PBS_O_WORKDIR

# Test run
mpirun -np 180  python -c "from mpi4py import MPI; print MPI.COMM_WORLD.Get_rank()"

# exit
exit 0
```
If things are working correctly, we should see in the output random integers from 0 to 179.