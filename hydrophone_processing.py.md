## About

A script that converts raw hydrophone data into a textfile showing decibels levels for frequencies of interest.

## Inputs

* A `.wav` file from the hydrophone
* A correction file produced for the soundcard being used in `.csv` format
* Frequencies of interest (defined in script) defined with min/max Hz e.g. 'big boat'

## Outputs

* `foi.txt` where each row in a second in time with a decibel measurement and each column is a frequency range of interest