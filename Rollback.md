# rollback.py

## Non Standard Python Dependencies
* [pgdata](https://github.com/smnorris/pgdata)
* psycopg2
* gdal
* numpy

## Description
Runs PostGIS rollback processes, which creates inventory layers, and disturbance layers for the rollback period.  Produces the rollback tiler configuration.

## Args
* [pathRegistry](Path-Registry) - specifies various input and output paths for the process
* [preprocessorConfig](Preprocessor-Config) - general configuration for preprocessing tools
* [subRegionConfig](Subregion-Config) - sub region specific data
* subRegionNames - optional comma delimited string specifying subregion names to process

## example command
_python ..\rollback.py --pathRegistry .\pathRegistry.json --preprocessorConfig .\preprocessorConfig.json --subRegionConfig .\subRegions.json --subRegionNames "Arrow, Boundary"_

This command roll back the inventory based on the configuration items provided, and produce the tiler output for the rollback portion of a simulation.

## possible development tasks:
* amalgamte with [historic](Historic-Processor) tool
