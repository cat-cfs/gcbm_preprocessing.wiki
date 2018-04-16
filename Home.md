# Development Status

Steps to run the current integration test case:
1. Check out the gcbm_preprocessing "cleanup" branch
2. find the integration directory, all required configuration files are here
3. customize integration\pathRegistry.json set the "Working_Dir" variable to point at a directory of your choosing.  With these scripts this should be a totally empty directory.
4. examine the commands in integration\runAll.bat you can run this batch file directly or run each of the commands in sequence. Please be aware of what these commands do:
   * preprocessorsetup copies external spatial data from M to the working dir you specified in step 3.  (This will take several minutes)
   * regionclipper clips the spatial input to the specified subregions
   * regiongridder grids the subregion's spatial data
   * rollback creates the inventory and rollback disturbances.  Creates the rollback tiler config
   * historic runs the historic slashburn process, creates the historic tiler config
5. at the end of the process you should have a pre-tiled layers directory that looks like this:

Development Status
  * [Region Clipper](Region-Clipper): working for BC Test case
  * [Region Gridder](Region-Gridder): working for BC Test case
  * [Rollback](Rollback): working for BC Test case
  * [Historic Processor](Historic-Processor): working for BC Test case
  * [Run tiler](Runtiler): working
  * [Future processor](Future-processor): working
  * recliner2GCBM.py in progress
  * configure_gcbm.py in progress 

