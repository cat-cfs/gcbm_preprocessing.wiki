# gcbminput.py
## Non Standard Python Dependencies
mojadata, simplejson

## Non Python Dependencies
recliner2GCBM

## Description
Creates GCBM input using the spatial outputs of the other preprocessor scripts, and aspatial inputs.

## GCBM Inputs created:
* tiled layers (using mojadata)
* gcbm input database (using recliner2GCBM)
* gcbm configuration (uses a gcbm template file)

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [preprocessorConfig](Preprocessor-Config) - general configuration for preprocessing tools
* [futureConfig](Future-Config) - configuration for future scenarios
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config
* tiler - optional argument whose presence indicates to run the tiler immediately after processing each scenario
* recliner2gcbm - optional argument whose presence indicates to prepare gcbm input database
* gcbmconfig - optional argument whose presence indicates to prepare gcbm config

## example command
_python ..\gcbminput.py --pathRegistry .\pathRegistry.json --preprocessorConfig .\preprocessorConfig.json  --futureConfig .\futureConfig.json --subRegionConfig .\subRegionConfig.json --tiler --recliner2gcbm --gcbmconfig_