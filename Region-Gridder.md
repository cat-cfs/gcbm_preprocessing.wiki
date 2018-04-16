# regiongridder.py

## Non Standard Python Dependencies
* [pgdata](https://github.com/smnorris/pgdata)
* psycopg2
* gdal

## Description
Creates and loads spatial data into postgis database, runs fishnetting/grid procedure in postgis

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [preprocessorConfig](Preprocessor-Config) - general configuration for preprocessing tools
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process

## example command
_python ..\regiongridder.py --pathRegistry .\pathRegistry.json --preprocessorConfig .\preprocessorConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Boundary"_

This command will create fishnetted, and gridded data (in a postGis database)
