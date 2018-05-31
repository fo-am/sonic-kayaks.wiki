### About

The GPS driver is written in Python 3. It deals with incoming data from the USB GPS device located at `/dev/ttyUSB*` on the Raspberry Pi. It's written in the loose style of a 'state model'. The script does the following: 
* Forces the device into [NMEA](http://gpsworld.com/what-exactly-is-gps-nmea-data/) mode 
* Sets the system date and time from the GPS device
* Processes and logs the relevant information if a FIX (position) is found, or records a NOFIX if no position is read
* Deals with dropouts in data feed and unplugging/replugging of hardware
* Pipes lat/lon information to a `fifo pipe` for downstream processing linked with the audio software. Different sounds are played to indicate FIX/NOFIX statuses.  

### Data format

Data is logged in a text file - `adv_gps.log` with comma separated values. Data headers are:

`date,time,latitude,longitude,altitude,num_sats,hdop,qi,code`

date: YYYY:MM:DD

time: HH:MM:SS

latitude: in decimal degrees

longitude: in decimal degrees

altitude: in meters

num_sats: number of satellites fixed

hdop: horizontal dilution of precision

qi: quality indicator

code: indicates if there is a FIX or NOFIX