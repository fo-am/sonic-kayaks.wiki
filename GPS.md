Global Positioning System (GPS) data is a vital component of the data collected with the sonic kayak. Latitudes and longitudes allow us to position data captured with the other sensors in space. 

### Hardware

Currently, the Sonic Kayaks setup uses BU-353S4 USB powered GPS modules to collect location data. 

### Switching to NMEA mode

The GPS device appears to begin producing data in SiRF binary mode. This is non-interpretable on the Raspberry Pi 2 linux operating system, so a switch to National Marine Electronics Association (NMEA) mode is required. NMEA is a standard data format for GPS devices, and provides an easily interpretable set of codes containing positional information and metadata. 

### Additional Information

Links to drivers, software and user manuals for the BU-353S4 can be found [here](http://usglobalsat.com/s-172-bu-353-s4-support.aspx). The [link](http://usglobalsat.com/s-172-bu-353-s4-support.aspx) also includes a download link for 'GPS Information', a Windows program that allows you to view the output from the GPS and see satellite positions and locks when the GPS is plugged in. 

### Issues

#### GPS is not getting any lock

Try performing a 'cold start' on the device. This can be issued through the free GPSInfo software for Windows, downloadable from the usglobalsat website. 


### Useful info

http://usglobalsat.com/store/gpsfacts/bu353s4_gps_facts.html
