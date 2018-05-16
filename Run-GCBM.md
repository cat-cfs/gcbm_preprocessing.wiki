# rungcbm.py
## Non Standard Python Dependencies
none

## Non Python Dependencies
moja/GCBM

## Description
Runs GCBM scenarios in parallel

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [preprocessorConfig](Preprocessor-Config) - general configuration for preprocessing tools
* [futureConfig](Future-Config) - configuration for future scenarios
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config

## example command
_python ..\rungcbm.py --pathRegistry .\pathRegistry.json --preprocessorConfig .\preprocessorConfig.json  --futureConfig .\futureConfig.json --subRegionConfig .\subRegionConfig.json_

## Possible development tasks
* add threading options number of python subprocesses, versus number of moja threads should be customizable
