Steps the current integration test case:
1. Check out the gcbm_preprocessing "cleanup" branch
2. find the integration directory, all required configuration files are here
3. customize integration\pathRegistry.json set the "Working_Dir" variable to point at a directory of your choosing
4. examine the commands in integration\runAll.bat you can run this batch file directly or run each of the commands in sequence. Please be aware of what these commands do:
  * 
5. at the end of the process

Development Status
  * [Region Clipper](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-regionclipper.py): working for BC Test case
  * [Region Gridder](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-regiongridder.py): working for BC Test case
  * [Rollback](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-rollback.py): working for BC Test case
  * [Historic Processor](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-historicprocessor.py): working for BC Test case
  * [Future processor](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-futureprocessor.py): in progress
  * [Run tiler](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-runtiler): in progress

Looking ahead:
* Re-package code used to run Recliner2GCBM
* Re-package code used to generate GCBM input
