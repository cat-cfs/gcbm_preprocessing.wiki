# historicprocessor.py

## Description
Runs the historic slashburn ArcPy processes, creates historic tiler configuration file.

Args
* [pathRegistry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Path-Registry) - specifies various input and output paths for the process
* preprocessorConfig - general configuration for preprocessing tools
* subRegionConfig - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config

## example command
_python ..\historicprocessor.py --pathRegistry .\pathRegistry.json --preprocessorConfig .\preprocessorConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Arrow, Boundary"_

This command will create fishnetted, and gridded copies for the sub-regions specified

## possible development tasks:
* integrate work from outside contracts
* multiprocess