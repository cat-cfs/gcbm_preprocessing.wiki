# runupdategcbmconfig.py

_this command line tool works, but will likely change soon_

## Non Standard Python Dependencies
none

## Description
Generates GCBM configuration for each scenario specified in the [futureConfig](Future-Config)

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [futureConfig](Future-Config) - configuration for future scenarios
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process. Names are defined in subregion config

## example command
_python ..\runupdategcbmconfig.py --pathRegistry .\pathRegistry.json --futureConfig .\futureConfig.json --subRegionConfig .\subRegionConfig.json --subRegionNames "Boundary"_

