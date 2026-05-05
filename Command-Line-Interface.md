# Compiling UFS
The first step of running UFS-Arctic is to obtain an executable of the UFS Weather Model. An existing, pre-compiled version can be specified, but it is recommended to run using the definitive version contained as a submodule within UFS-Arctic to ensure compatability. An existing wrapper script, `compile_ufs.sh` exists to simplify this process.

## Options:
- `-s | --system SYS`: Target system (default: `ursa`)
- `-c | --compiler COMP`: Target compiler (default: `intelllvm`

## Compile Flags:
- `-DDEBUG=OFF` 
- `-DAPP=S2S`
- `-DREGIONAL_MOM6=ON`
- `-DMOVING_NEST=OFF`
- `-DCCPP_SUITES=FV3_GFS_v17_coupled_p8_ugwpv1`


# Workflow Preparation
There is a template for automating run setups inside the `run_workflow.sh` script in the top-level directory. This will call the primary driver script, `workflow/submit_workflow.sh`. The command-line interface details for calling this driver script directly are below.

## Required Options:
- `--date YYYYMMDD`: The start date for the forecast cycle (e.g., `20191028`)
- `--hours N`: Run length in hours.
- `--res RES`: Atmospheric resolution (e.g., `C918`)

## Optional Configuration:
- `--run-dir PATH`: Absolute path for where the model directory will be placed (default: `/scratch4/BMC/${SACCT}/${USER}/stmp`)
- `--job-name NAME`: Name of the model directory (default: `${RES}_${DATE}_${HOURS}HRS`)
- `--system SYS`: Target system (default: `ursa`)
- `--compiler COMP`: Target compiler (default: `intelllvm`)
- `--ufs-dir PATH`: Path to an existing UFS directory containing `build/ufs_model` and `modulefiles`.
- `--step STEP`: Executes a single, isolated step. Options are: `all`, `prep_ocn`, `prep_ice`, `prep_atm` (default: `all`)
- `--norun`: Prepares directory and inputs, but skips submitting the actual model run.