# Score-P Workflow

Module and job submission details are for *archer2*.

## Load required modules

Scalasca and/or Score-P is incompatible with the Cray performance profiling tools, so these modules first need to be unloaded.
`module spider scalasca` can be used to find the most up-to-date version of Scalasca.

To load:
```
module unload perftools perftools-base  # or module unload perftools-lite perftools-base
module load other-software/1.0 scalasca/2.6.1-cray
```

## Add `scorep` to make file

The compiler alias (e.g. `ftn` for Cray Fortran on *archer2*) is prefixed with `scorep --user`, e.g. in a Makefile for Fortran:
```
PREP		= scorep --user
COMPILER        = $(PREP) ftn

# ...

$(COMPILER) $(COMPFLAGS) $(PROGDIR)main.F90
```

The executable is then built using `make` as per usual.

At this point, it is useful to designate the directory containing the executable and any required input files and submission script as Score-P-specific, and duplicate it for subsequent experiments, to avoid software outputs.

## Add `scorep` measurements to submission script

Measurements are set via environment variables. Generally best to start with summary measurements (default, when no environment variables are set).
Available measurements via: `scorep-info config-vars --full`

Good practice to specify an experiment directory for `scorep` output, e.g. `export SCOREP_EXPERIMENT_DIRECTORY=scorep_sum`.

## Submit job

`sbatch <submission_script.sh>`

## View Summary Report

To create and view a summary analysis report, use the `cube` GUI:
`cube scorep_sum/profile.cubex`

Alternatively, to get a hierarchy of metrics, use `scalasca examine`, which can be accessed using the alias `square`. In this case, use the experiment *directory* rather than the cubex file as the argument:
`square scorep_sum`

## Filtering for Tracing Experiments

Filtering out e.g. frequently visited but quickly executed regions helps minimise the measurement overhead. Score-P gives information to aide in setting up filtering, and also in allocating memory for the experiment.

### Summary analysis result scoring

`scorep-score <experiment_directory>/profile.cubex`

This summarises buffer sizes required for various components, alongside their stats: number of visits, total time, time/visit...
In this report "com" is for "combined".

Can break down this analysis by function, using the `-r` option.

Pay particular attention to the recommended setting for `SCOREP_TOTAL_MEMORY`.

### Filter Configuration

Filtering options are set in a text file, and can specify routines to include and exclude, e.g.
``` scorep.filt
SCOREP_REGION_NAMES_BEGIN
EXCLUDE
    plm*
    dplm*
    *_init*
    var_coll_dph$variables*
    pmm*
    dpmm*
    pmm1*
    dpmm1*
    *set*
SCOREP_REGION_NAMES_END
```

The effect of this filter set can be previewed using `scorep score -f scorep.filt <experiment_directory>/profile.cubex`, where `scorep.filt` is the file containing the filter specs. It predicts the resources required for the tracing experiment.

## Apply filter to new summary experiment

*Skip this step if not using filtering for trace experiment.*

Running a new summary experiment allows parameters to be checked before carrying out the tracing, and gives an indication of measurement overheads.

Set up or modify the job submission script, to include environment variables that define the trace experiment. Using the estimate from `scorep score`, it is best to set the memory allocation for the experiment, e.g.
`export SCOREP_TOTAL_MEMORY=375M`

Measurements include any available PAPI events, e.g.
`export SCOREP_METRIC_PAPI=PAPI_L2_DCM,PAPI_L2_DCH,L2_PREFETCH_HIT_L2,L2_PREFETCH_HIT_L3`
or "perf" metrics provided by Linux, e.g.
`export SCOREP_METRIC_PERF=L1-dcache-load-misses,L1-dcache-loads`

*Off-core counters like `cray_zenl3:::UNC_L3_CACHE_MISS[:ALL]` have a huge overhead, it seems; in Leeds Spherical Dynamo testing, they slowed execution about 80x.*

Apply the filter, e.g.
`export SCOREP_FILTERING_FILE=../config/scorep.filt`

Analyse the results as previously.

## Trace Experiment

Set up memory allocation and hardware performance counters as above, and add the following to the submission script:
`export SCOREP_ENABLE_TRACING=true`

# Instrumentation via Score-P API

To target a specific region in the code:
```fortran
#include "scorep/SCOREP_User.inc"

subroutine foo
	! declaration
	SCOREP_USER_REGION_DEFINE( my_region_handle )
	
	SCOREP_USER_REGION_BEGIN( my_region_handle, "foo", SCOREP_USER_REGION_TYPE_COMMON )

	! region of interest
	
	SCOREP_USER_REGION_END( my_region_handle )
end subroutine foo
```

# Scalasca Automated Trace Analysis

