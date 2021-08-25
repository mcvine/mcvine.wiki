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
Script
```
#!/bin/bash
#test-mpi.sh

#SBATCH --qos=debug
#SBATCH --time=5
#SBATCH --nodes=2
#SBATCH --tasks-per-node=32
#SBATCH --constraint=haswell

export MCVINE_MPI_LAUNCHER=slurm
export HDF5_USE_FILE_LOCKING=FALSE
export PATH=$HOME/.conda/envs/mcvine-py38/bin:$PATH

srun -n 2 python -c "from mpi4py import MPI; print(MPI.COMM_WORLD.Get_rank())"
```

Run
```
$ sbatch test-mpi.sh
$ sqs
```

## More examples
See https://github.com/mcvine/training/blob/master/nersc/

## Use mcvine in jupyter.nersc.gov jupyter notebook/lab environment

* Installed ipykernel in mcvine-py38
* Added kernel spec file `~/.local/share/jupyter/kernels/mcvine/kernel.json`
  ```
  {                                                                                                                                                                                                      
   "argv": [                                                                                                                                                                                             
    "~~~HOME~~~/.conda/envs/mcvine-py38/bin/python",                                                                                                                                        
    "-m",                                                                                                                                                                                                
    "ipykernel_launcher",                                                                                                                                                                                
    "-f",                                                                                                                                                                                                
    "{connection_file}"                                                                                                                                                                                  
   ],                                                                                                                                                                                                    
   "display_name": "mcvine",                                                                                                                                                                             
   "language": "python"                                                                                                                                                                                  
  }
  ```

# Useful commands
Interactive session

```salloc --nodes 1 --qos interactive --time 01:00:00 --constraint haswell```

Cancel jobs

```scancel ...```
