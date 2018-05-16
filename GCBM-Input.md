# gcbminput.py
## Non Standard Python Dependencies
mojadata, recliner2GCBM, simplejson

## Description
Creates GCBM input using the spatial outputs of the other preprocessor scripts, and aspatial inputs.
GCBM Inputs created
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
* gcbmconfig - optional argument whose presence indicates to 

## example command
_python ..\runtiler.py --tilerConfig .\01a_pretiled_layers\scenario_A_tilerConfig.json --outputPath .\01b_tiled_layers\SCEN_A --transitionRulesOutPath .\01b_tiled_layers\SCEN_A\transition_rules.csv_