# preprocessorsetup.py

## Non Standard Python Dependencies
none

## Description
Prepares workings directory by copying in external data and tools from network drive.  Uses the [path registry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) to determine locations of files

## Args
* [pathRegistry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) - specifies various input and output paths for the process
* [subRegionConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Subregion-Config) - sub region specific data]
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config
* flags - optional flag whose presence indicates to prepare specified inputs:
  * spatial - copy all external spatial data to the working directory
  * aspatial - copy all aspatial data to the working directory
  * tools - copy all tools to working directory
  * future - copy future scenario data to the to each sub region's pre-tiled layers directory

## example command
_python ..\preprocessorsetup.py --pathRegistry .\pathRegistry.json --subRegionConfig .\subRegionConfig.json --subRegionNames "Boundary" --spatial --aspatial --tools --future_

This command will set up the working directory specified in the path registry with spatial, aspatial, tools, and future scenarios in place

## possible development tasks:
* comparison: add code to detect whether data on network is identical to the data in the working directory
* generalization: cloud, or non-mapped directory support 
