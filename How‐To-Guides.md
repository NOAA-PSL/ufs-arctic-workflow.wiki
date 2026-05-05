How to run the workflow with an pre-compiled UFS directory
==========================================================
If you have already compiled a version of the UFS Weather Model that you would like to test with the UFS-Arctic workflow, you can do so by specifying an external UFS directory. *This directory must contain `build/ufs_model` and `modulefiles`*.

**Note**: Different versions of UFS may not be compatible with the workflow.

When using: `run_workflow.sh`:
1. Open `run_workflow.sh`
2. Locate the `UFS_DIR` variable in the user-adjusted parameters
3. Set it to the absolute path of your existing directory.
4. Run `./run_workflow.sh` as normal.

When using command line call directly:
```
sbatch <sbatch-options> ./workflow/submit_workflow.sh --ufs-dir <path/to/ufs/directory/> [other options ...]
```

How to run a specific workflow step
===================================
If you would like to run only one part of the workflow (for example, you may wish to only generate atmosphere initial conditions), then you can do so with the `--step` flag.

Available options are:
- `prep_ocn`: Generates ocean initial files
- `prep_ice`: Generates ice initial files
- `prep_atm`: Generates atmosphere initial files

When using `run_workflow.sh`:
1. Open `run_workflow.sh`
2. Add the step to the command inside the loop: `CMD+=("--step" "prep_ocn")`
3. Run `./run_workflow.sh`.

When using command line call directly:
```
sbatch <sbatch-options> ./workflow/submit_workflow.sh --step <step-to-run> [other options ...]
```