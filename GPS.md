Global Positioning System (GPS) data is a vital component of the data collected with the sonic kayak. Latitudes and longitudes allow us to position data captured with the other sensors in space. 

### Hardware
Currently, the Sonic Kayaks setup uses a UBLOX NEO-M8N GPS+Compass (designed for use with Pixhawk autopilots - with Hirose connectors). 

_Previously, a BU-353S4 USB powered GPS module was used to collect location data._

#### Modifying connections 

The GPS is connected to the Raspberry PI through a Serial UART connection. This means that the connectors need to be changed to 'servo' style pins so that they can be attached to the pins on the Raspberry Pi.

To do this, the existing connector was snipped off, the wires striped back and crimped with new connectors. Once all 4 connectors have been crimped, they can be pushed into a plastic 4x1 plug [red/black/yellow green] to plug into pins 4,6,8 & 10. These are 5V power, ground, UART Tx and UART Rx. **Note that the GPS Rx goes to RPi Tx and vice versa**.  

### Switching to NMEA mode

The GPS device appears to begin producing data in SiRF binary mode. This is non-interpretable on the Raspberry Pi 2 linux operating system, so a switch to National Marine Electronics Association (NMEA) mode is required. NMEA is a standard data format for GPS devices, and provides an easily interpretable set of codes containing positional information and metadata. 

### Additional Information

Links to drivers, software and user manuals for the BU-353S4 can be found [here](http://usglobalsat.com/s-172-bu-353-s4-support.aspx). The [link](http://usglobalsat.com/s-172-bu-353-s4-support.aspx) also includes a download link for 'GPS Information', a Windows program that allows you to view the output from the GPS and see satellite positions and locks when the GPS is plugged in. 

### Issues

#### GPS is not getting any lock

Try performing a 'cold start' on the device. This can be issued through the free GPSInfo software for Windows, downloadable from the usglobalsat website. 


### Useful info

http://usglobalsat.com/store/gpsfacts/bu353s4_gps_facts.html


