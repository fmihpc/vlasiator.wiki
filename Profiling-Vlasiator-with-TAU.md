
Set different profiling options for TAU with environment variables
```
export TAU_CALLPATH=1
export TAU_CALLPATH_DEPTH=100
#export TAU_SAMPLING=1
export TAU_PROFILE_FORMAT=merged
#export TAU_VERBOSE=1
#export TAU_VERBOSE_FILES=1
```

Vlasiator compiled with phiprof does not require re-compilation to work with TAU. Simply launch with:
```
srun tau_exec -T pthread,mpi,phiprof,papi ./vlasiator --run_config Configuration.cfg
```

This example uses `pthread` instead of `openmp`: Add unformation