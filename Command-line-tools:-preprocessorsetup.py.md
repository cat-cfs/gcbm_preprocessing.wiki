# preprocessorsetup.py

## Description
copies external data from network drive into working directory.  Uses the path registry to determine locations of files

## example command
_python python ..\preprocessorsetup.py --pathRegistry .\pathRegistry.json_

## possible development tasks:
-comparison: add code to detect whether data on network is identical to the data in the working directory
-generalization: cloud, or non-mapped directory support 
