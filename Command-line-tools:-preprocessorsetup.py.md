# preprocessorsetup.py

## Non Standard Python Dependencies
none

## Description
copies external data from network drive into working directory.  Uses the [path registry](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) to determine locations of files

## example command
_python ..\preprocessorsetup.py --pathRegistry .\pathRegistry.json_

This command will copy external data from the original path specified in the path registry _Source_External_Spatial_Dir_ variable to the path specified by the _External_Data_Dir_

## possible development tasks:
* comparison: add code to detect whether data on network is identical to the data in the working directory
* generalization: cloud, or non-mapped directory support 
