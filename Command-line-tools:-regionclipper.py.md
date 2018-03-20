# regionclipper.py

## Description
Runs the ArcPy clipping/copying methods, to create sub-region specific spatial inputs

Uses the following configuration items
* [path registry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Path-Registry) - specifies various input and output paths for the process
* region clipper config
* subregion config

## Example Command
_python ..\regionclipper.py --pathRegistry .\pathRegistry.json --regionClipperConfig .\regionClipperConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Boundary"_

