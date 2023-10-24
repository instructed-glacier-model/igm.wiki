There were major change with the former IGM released before August 2023,

- The all-in-one igm class was split into multiple indendent modules/files (functions) that may work independently

- igm is no longer a class, but a package with a number of functions

- state is a variable that contains all "state" variables, e.g. state.thk permits to access ice thickness, it replaces the former glacier, but without the functions.

- all parameters are handled separately in params

- Each modules have a series of function. The most important are params_XXX(parser), init_XXX(params,state) and pdate_XXX(params,state), which provide the parameters, initialize and update the quantity XXX within the time iteration. 

- former geology.nc and observation.nc are now merged into input.nc

- former output ex.nc file is now called output.nc, while ts.nc is called now output_ts.nc

- rename following parameters:

      RGI      ->       oggm_RGI-ID
      resample ->       coarsen
      tstart   ->       time_start
      tend     ->       time_end
      tsave    ->       time_save
      dtmax    ->       time_step_max

By default, IGM implements the Physics Informed Deep Learning emulators, but the former emulator can still used provided:

- calling module iceflow_v1 instead os iceflow
- the path the emulator must be provided
- should you used the optimize module for iceflow_v1, then use the optimize_v1
- should you used the particle module for iceflow_v1, then use the particle_v1

- 23 oct 2023: there were major update of module and parameter name, use the script patch_reform_names.py to update your parameters or user-defined modules as follows:

`bash
python patch_reform_names.py params.json
python patch_reform_names.py mymodule.py
`
which will produce a copy of the former (params_old.json, mymodule_old.py) and the new (reformed) ones  (params.json, mymodule.py), check the diff before using them.
