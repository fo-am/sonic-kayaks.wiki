## About

This script takes the output of `hydrophone_processing.py` (which is a set of frequencies of interest, with decibel data for each second) and links them to GPS data, producing a vector file that can be mapped. 

A key part of the script is calculating the lag involved in GPS logging, before a fix is found. This is an attempt to correctly marry up positional information with the data from the hydrophone (starts recording when plugged in). 

foi = Frequency of Interest (pre-defined bands of frequency that have been selected from the hydrophone data). Currently consists of big_boat and medium_boat. 

## Input

* `foi.txt` - the output from `hydrophone_processing.py`
* `adv_gps.log` - a subset of the raw GPS log relating to the same data collection period

## Output

* `hydro_foi_test1.geojson` - a GeoJSON layer with lat/lon positions and date/time/foi attribute information. 
