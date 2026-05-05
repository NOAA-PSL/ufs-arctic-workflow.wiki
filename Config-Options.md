There are a number of options for config located in `config/config.in`. Normally these should not be adjusted, but you may want to change them depending on your needs.

## Global & Execution Variables
| Variable | Description | Default |
| -------- | -------- | -------- | 
| `CDATE` | Cycle start date and hour (`YYYYMMDD`) | Passed in |
| `CDATEprior` | Date/time exactly 24 hours prior to `CDATE` | Automatically calculated |
| `NHRS` | Total number of forecast hours | Passed in |
| `SACCT` | SLURM account for job execution | Passed in |
| `NLN` | Command used to create symbolic links | `ln -sf` |
| `APRUNS` | Wrapper for single-task `srun` executions | `srun --ntasks=1 ...` |
| `APRUNC` | Wrapper for multi-task `srun` executions | `srun --ntasks=6 ...` |

## Ocean (MOM6) Variables
| Variable | Description | Options | Default |
| -------- | -------- | -------- | -------- | 
| `OCNINTYPE` | Source of the initial condition data | `gefs`, `rtofs` | `gefs` |
| `OCN_CASE` | Name of the destination ocean grid. | `ARC12` | `ARC12` |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |