# futureprocessor.py

## Non Standard Python Dependencies
* numpy
* gdal

## Description
Processes future scenarios. Creates future [tiler config](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-runtiler) for each scenario.  The future scenario tiler configs are based on (and require) the historic tiler configuration. Optionally launches the tiler for each scenario processed.

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [futureConfig](Future-Config) - configuration for future scenarios
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config

## example command
_python ..\futureprocessor.py --pathRegistry .\pathRegistry.json --futureConfig .\futureConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Arrow,Boundary"_

This command will process future scenarios, and create tiler configurations for each future scenario.  

## possible development tasks:
* review methods
* integrate outside work
* multiprocess