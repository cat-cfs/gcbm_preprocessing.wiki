# futureprocessor.py

## Non Standard Python Dependencies
* numpy
* gdal
* mojadata (if --runtiler specified)

## Description
Processes future scenarios. Creates future [tiler config](https://github.com/cat-miti/gcbm_preprocessing/wiki/Command-line-tools:-runtiler) for each scenario.  The future scenario tiler configs are based on (and require) the historic tiler configuration. Optionally launches the tiler for each scenario processed.

## Args
* [pathRegistry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) - specifies various input and output paths for the process
* [futureConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Future-Config) - configuration for future scenarios
* [subRegionConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config
* runtiler - optional argument whose presence indicates to run the tiler immediately after processing each scenario

## example command
_python ..\futureprocessor.py --pathRegistry .\pathRegistry.json --futureConfig .\futureConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Arrow,Boundary"_

This command will process future scenarios, and create tiler configurations for each future scenario.  

## possible development tasks:
* review methods
* integrate work from outside contracts
* multiprocess