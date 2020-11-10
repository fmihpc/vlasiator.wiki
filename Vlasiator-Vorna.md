# Vlasiator on Vorna

## Logging in from outside the university network.

The login host, `turso.cs.helsinki.fi`, is only available inside the university network. To access it from the outside, you need to go via a jump host. To make matters easy, you can add a block like this to your `~/.ssh/config` (create the file if it does not exist yet):

```
Host vorna
   ProxyJump login.physics.helsinki.fi
   Hostname turso.cs.helsinki.fi
   User <universityUsername>
```

Remember to use ```ssh-copy-id <user>@<host>``` to copy your ssh-key to a target machine, enabling passwordless logins. The ProxyJump is the easiest way to pass through one or more jump hosts, but for a fully passwordless login, ssh-key needs to be copied for each proxy host. 

## Building Vlasiator
Vlasiator requires the following module environment:

     module load GCCcore/8.3.0
     module load OpenMPI
     module load Eigen
     export VLASIATOR_ARCH="vorna_gcc"

It is suggested to place these commands in your `~/.bashrc` file and job scripts. The intel makefile on Vorna is not recommended and can cause all sorts of problems.

NOTE: Do not load other modules like Python on top of this or your loaded module system can change due to dependcies!

# Running Vlasiator jobs on Vorna

IMPORTANT: Place your executables/binaries in `$PROJ` (`/proj/username/`) or a subdirectory of that. Some applications SEGFAULT if binary is striped over multiple OST's. Alternatively, you can create a stripe=1 directory:

     mkdir $WRKDIR/bindir
     lfs setstripe -c 1 $WRKDIR/bindir

However, `$PROJ` is a better place for the binary. Run your jobs in `$WRKDIR` (`/wrk/user/username/`), not in `$PROJ`.
When the job has started, check the slurm output. If you see an error message about not being able to allocate disk space (0B available), cancel the job (`scancel JOBID`) and re-submit. a `wait` command was added to the jobscript to attempt to mitigate this LUSTRE quota reporting error.

## Method 1 (srun) (recommended)

here is an example job script

     #!/bin/bash                                                                                                                           
     #SBATCH --time=0-00:10:00                                                                                                             
     #SBATCH --job-name=Vlas_jobname                                                                                                     
     #SBATCH --partition=test                                                                                                              
     ##test short medium long   20min 1d 3d 7d                                                                                                             
     #SBATCH --exclusive                                                                                                                   
     #SBATCH --nodes=1                                                                                                                     
     #SBATCH -c 8                  # CPU cores per task                                                                                    
     #SBATCH -n 4                  # number of tasks (4xnodes)                                                                             
     #SBATCH --mem=52G             # memory per node                                                                                                   
     
     #Vorna has 2 x 8 cores                                                                                                                
     cores_per_node=16
     
     module load GCCcore/8.3.0
     module load OpenMPI
     module load Eigen
     executable="/proj/username/vlasiator"
     configfile="./Magnetosphere_small.cfg"
     umask 007
     cd $SLURM_SUBMIT_DIR
     wait
     
     #--------------------------------------------------------------------                                                                 
     #---------------------DO NOT TOUCH-----------------------------------                                                                 
     nodes=$SLURM_NNODES
     ##threads per job (equal to -c == SLURM_CPUS_PER_TASK)                                                                                                      
     t=$SLURM_CPUS_PER_TASK
     #Hyperthreading                                                                                                                      
     ht=2
     #Change PBS parameters above + the ones here                                                                                          
     total_units=$(echo $nodes $cores_per_node $ht | gawk '{print $1*$2*$3}')
     units_per_node=$(echo $cores_per_node $ht | gawk '{print $1*$2}')
     tasks=$(echo $total_units $t  | gawk '{print $1/$2}')
     tasks_per_node=$(echo $units_per_node $t  | gawk '{print $1/$2}')
     export OMP_NUM_THREADS=$t
     export OMPI_MCA_btl_openib_allow_ib=1
     export I_MPI_PMI_LIBRARY=/usr/lib64/libpmi.so

     srun --mpi=pmix -n 1 -N 1 $executable --version
     srun --mpi=pmix -n $tasks -N $nodes $executable --run_config=$configfile

This was tested with the following module environment active. You may get information about module switches as compute nodes may have a slightly different module environment.

       1) GCCcore/8.3.0
       2) zlib/1.2.11-GCCcore-8.3.0
       3) binutils/2.32-GCCcore-8.3.0
       4) GCC/8.3.0-2.32
       5) numactl/2.0.12-GCCcore-8.3.0
       6) XZ/5.2.4-GCCcore-8.3.0
       7) libxml2/2.9.9-GCCcore-8.3.0
       8) libpciaccess/0.14-GCCcore-8.3.0
       9) hwloc/2.0.3-GCCcore-8.3.0
      10) OpenMPI/4.0.1-GCC-8.3.0-2.32
      11) Eigen/3.3.4

Currently trying to run from the command line with srun results in errors. For running from the command line, try mpirun.

## Method 2 (mpirun)

Running with mpirun requires replacing the final two lines of the srun job script with the following:
     
     mpirun -n 1 $executable --version
     mpirun -n $tasks $executable --run_config=$configfile

# Background on building libraries on Vorna
Zoltan and Boost need to be built for GCC. For other required libraries, follow the standard Vlasiator install instructions. This building has already been done and users should be able to directly use the libraries found in `/proj/groups/spacephysics`. These instructions are in case they need to be rebuilt for some reason.

First download and unpack the source code

     wget http://www.cs.sandia.gov/~kddevin/Zoltan_Distributions/zoltan_distrib_v3.83.tar.gz
     wget http://freefr.dl.sourceforge.net/project/boost/boost/1.69.0/boost_1_69_0.tar.bz2
     tar xvf zoltan_distrib_v3.83.tar.gz 2> /dev/null
     tar xvf boost_1_69_0.tar.bz2

## Zoltan
Make and install

     mkdir zoltan-build
     cd zoltan-build
     ../Zoltan_v3.83/configure --prefix=/proj/group/spacephysics/libraries/gcc/8.3.0/zoltan/ --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong
     make -j 8
     make install

Clean up

     cd ..
     rm -rf zoltan-build Zoltan_v3.83


## Boost
Make and install

     cd boost_1_69_0
     ./bootstrap.sh
     echo "using gcc : 8.3.0 : mpicxx ;" >> ./tools/build/src/user-config.jam
     echo "using mpi : mpicxx ;" >> ./tools/build/src/user-config.jam
     ./b2 -j 8
     ./b2 --prefix=/proj/group/spacephysics/libraries/gcc/8.3.0/boost/ install

Clean up

     cd ..
     rm -rf boost_1_69_0
