# regiongridder.py

## Non Standard Python Dependencies
arcpy, archook

## Description
Runs the fishnet and grid inventory ArcPy processes.  

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [preprocessorConfig](Preprocessor-Config) - general configuration for preprocessing tools
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process

## example command
_python ..\regiongridder.py --pathRegistry .\pathRegistry.json --preprocessorConfig .\preprocessorConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Boundary"_

This command will create fishnetted, and gridded copies for the sub-regions specified

## possible development tasks:
* integrate work from outside contracts
* multiprocess
