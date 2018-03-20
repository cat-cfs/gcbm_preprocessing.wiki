# regionclipper.py

## Non Standard Python Dependencies
arcpy, archook

## Description
Runs the ArcPy clipping/copying methods, to create sub-region specific spatial inputs

## Args
* [path registry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) - specifies various input and output paths for the process
* region clipper config
* subRegionConfig - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process

## Example Command
_python ..\regionclipper.py --pathRegistry .\pathRegistry.json --regionClipperConfig .\regionClipperConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Boundary"_

