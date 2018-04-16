# recliner2GCBM.py

_this command line tool works, but will likely change soon_


## Non Standard Python Dependencies
none

## Other Dependencies
* Recliner2GCBM
* Archive Index database

## Description
Generates GCBM input database for each scenario specified in the [futureConfig](Future-Config)

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [futureConfig](Future-Config) - configuration for future scenarios
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config

## example command
_python ..\recliner2GCBM.py --pathRegistry .\pathRegistry.json --futureConfig .\futureConfig.json --subRegionConfig .\subRegionConfig.json --subRegionNames "Boundary"_

This command will process future scenarios, and create tiler configurations for each future scenario.  

## possible development tasks:
* pipe standard output from Recliner2GCBM into python log
* handle Recliner2GCBM errors