# Workflow Directory Structure
- `config/`: Contains global `config.in` and resolution-specific templates.
- `workflow/`: Contains logic for running the file preparation steps.
- `workflow/atm/`: FV3 Atmosphere initial file generation.
- `workflow/ocn/`: MOM6 Ocean initial file generation.
- `workflow/ice/`: CICE6 Ice initial file generation.
- `workflow/mesh/`: Various utility scripts for generating SCRIP formats and unstructured meshes.

# Output Model Directory Structure
- `INPUT/`: Contains all generated ICs, LBCs, mesh files, and grid specifications
- `PREP/`: This is where the workflow initial file generation is done. This may be useful to check if files are not generated correctly.
- `.status/`: Hidden directory containing empty flag files to track progress and allow resuming a failed workflow. *Deleting these files and rerunning the workflow for this directory/job will regenerate files*.