# regionclipper.py

## Non Standard Python Dependencies
arcpy, archook

## Description
Runs the ArcPy clipping/copying methods, to create sub-region specific spatial inputs

## Args
* [path registry](Path-Registry) - specifies various input and output paths for the process
* [regionClipperConfig](Region-Clipper-Config) - config file specifying clip and copy tasks
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process

## Example Command
_python ..\regionclipper.py --pathRegistry .\pathRegistry.json --regionClipperConfig .\regionClipperConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Boundary"_

## possible development tasks:
* de-arc (options, including PostGIS, and R are under review )
