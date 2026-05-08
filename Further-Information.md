# More Guides

## How to generate ocean mask file from supergrid and topography
1. Download and compile [FRE-NCtools](https://github.com/NOAA-GFDL/FRE-NCtools.git) (If you have trouble with the final `make install` option that is fine, just go to `FRE-NCtools/build/bin/` to access the executables directly)
2. Obtain the following ocean grid files:
  - `ocean_topog.nc      # Contains depth information`
  - `horizontal_grid.nc  # Supergrid file must have this name`
3. If needed, add `ntiles` to the horizontal grid:
```
ncap2 -O -s 'defdim("ntiles",1)' horizontal_grid.nc horizontal_grid.nc
```
4. Generate a solo mosaic with FRE-NCtools:
```
srun --account ufs-artic -n 1 make_solo_mosaic --num_tiles 1 --dir files/
```
5. Move the file `solo_mosaic.nc` in with the other two grid files
6. Generate the mask file:
```
srun --account ufs-artic -n 1 make_quick_mosaic --input_mosaic files/solo_mosaic.nc --ocean_topog files/ocean_topog.nc --sea_level 1.0
```

(***NOTE***: Whatever value is used for `sea_level` here MUST match `MINIMUM_DEPTH` in your `MOM_input` file. MOM6 generates its mask internally and the coupler will check if that mask matches the one in the ESMF grid generated from the mask file generated here. If it doesn't match, it will crash.)

## Generating the ESMF grid
0. Generate a mask file following the previous instructions first. 
1. Go to mesh scripts in workflow (ufs-arctic-workflow/workflow/mesh) and link to all ocean grid files INCLUDING MASK.
2. If needed, name the supergrid file to `ocean_hgrid.nc`:
```
mv horizontal_grid.nc ocean_hgrid.nc
```
3. If needed, place center coordinates (`x(ny, nx)` and `y(ny, nx)` into the mask file:
```
python add_center_coords.py
```
4. Edit the mesh generation script for slurm account, output/input file names, etc
5. Run mesh generation script:
```
sbatch mesh_gen_job.sh
```
6. Move final output file (`$OUTFILE`) to your grid directory!

## Notes on Running with CICE6
Currently, the CICE6 test configuration is still a work in progress. Some of the considerations made when setting up the working test case:
* To avoid using the aoflux coupling in runs, the atmosphere needs to fully cover the ocn/ice grid
* The atmosphere->ocn/ice mapping leads to failure unless mapping types in ufs coupling are switched to `mapbilnr_nstod`. [This fork of the UFS Weather Model](https://github.com/kristinbarton/ufs-weather-model) has a `ufs.arctic` coupling mode which accomplishes this.
* There seem to be momentarily large salinity values in MOM6 at the start of the run, which is why the SSS limit is adjusted upwards. The large values do not show up in the final output.
* Running CICE6 with `omp_num_threads=2` lead to a floating point exception in the `ice_import_export.F90` routine. It seems that threading is not fully supported in CICE6, so this must be set to 1 to work correctly.
* Take care when generating ice initial conditions files, as if there is ice concentration over a masked land cell it will lead to a floating point exception in the CICE6 model.

See [this UFS Github Discussion](https://github.com/ufs-community/ufs-weather-model/discussions/2657) for more information on some of the errors encountered in setting up the configuration.

### Generating CICE6 grid files
**This may result in a file with all `NaN`s for the mask. If that happens, copy the mask from the ocean files into the ice files.**

The following grid files are needed to run CICE6:
* `grid_cice_NEMS_mx{res}.nc`
* `kmtu_cice_NEMS_mx{res}.nc`

See generated files for the existing MOM6 Arctic test case on Ursa here: `/scratch4/BMC/ufs-artic/Kristin.Barton/files/ufs_arctic_development/cice6_grid_gen/grid_files/`

These must be generated based on the MOM6 mesh and can be done with the [UFS_Utils](https://github.com/ufs-community/UFS_UTILS) `cpld_gridgen` utility.

This requires the following files:
* `grid.nml` namelist file (see example on Here here: `/scratch4/BMC/ufs-artic/Kristin.Barton/files/ufs_arctic_development    /cice6_grid_gen/grid.nml`)
* `ocean_hgrid.nc` MOM6 supergrid file
* `ocean_topog.nc` MOM6 bathymetry file
* `ocean_mask.nc` MOM6 landmask file
* `topo_edit.nc` The program may attempt to read in a topographic edit file even if it is not used (example of an empty topo edit file can be found here: `/scratch4/BMC/ufs-artic/Kristin.Barton/files/mesh_files/ARC12/GRID/empty_topo_edit.nc`)
* FV3 input files (mesh, mosaic, etc)

Running `cpld_gridgen` will generate the first of the two grid files. The second can be generated from the first using the command `ncks -O -v kmt grid_cice_NEMS_mx{res}.nc kmtu_cice_NEMS_mx{res}.nc` (for whichever resolution, `{res}`, was specified in the namelist file.)