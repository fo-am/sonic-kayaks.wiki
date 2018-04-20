The GPS driver is written in Python 3. It deals with incoming data from the USB GPS device located at `/dev/ttyUSB*` on the Raspberry Pi. The script does the following: 
* Forces the device into [NMEA](http://gpsworld.com/what-exactly-is-gps-nmea-data/) mode 
* Sets the system date and time from the GPS device
* Processes and logs the relevant information if a FIX (position) is found, or records a NOFIX if no position is read
* Deals with dropouts in data feed and unplugging/replugging of hardware
* Pipes lat/lon information to a `fifo pipe` for downstream processing linked with the audio software 