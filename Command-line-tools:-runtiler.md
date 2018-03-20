# runtiler.py

## Description
Uses tilerconfigs to prepare spatial inputs for GCBM.  Uses relative paths, making tilerconfigs, and pretiled spatial layers packageable

## Args
* [tilerConfig](https://github.com/cat-miti/gcbm_preprocessing/wiki/Configuration:-Path-Registry) - specifies various input and output paths for the process
* outputPath - directory where GCBM tiled layers will be written
* transitionRulesOutPath - path where the tiler output "transitionRules.csv" is written

## example command
_python ..\runtiler.py --tilerConfig .\01a_pretiled_layers\scenario_A_tilerConfig.json --outputPath .\01b_tiled_layers\SCEN_A