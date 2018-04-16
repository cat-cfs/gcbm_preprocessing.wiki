# recliner2GCBM.py

## Non Standard Python Dependencies
none

## Other Dependencies
* Recliner2GCBM
* Archive Index database

## Description
Generates GCBM input database for each scenario specified in the [futureConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Future-Config)

## Args
* [pathRegistry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) - specifies various input and output paths for the process
* [futureConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Future-Config) - configuration for future scenarios
* [subRegionConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config

## example command
_python ..\recliner2GCBM.py --pathRegistry .\pathRegistry.json --futureConfig .\futureConfig.json --subRegionConfig .\subRegionConfig.json --subRegionNames "Boundary"_

This command will process future scenarios, and create tiler configurations for each future scenario.  

## possible development tasks:
* pipe standard output from Recliner2GCBM into python log
* handle Recliner2GCBM errors