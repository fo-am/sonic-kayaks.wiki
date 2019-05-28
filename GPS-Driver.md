### About

The GPS driver is written in Python 3. It deals with incoming data from the UART connected GPS device located at `/dev/ttyS0` on the Raspberry Pi. It's written in the loose style of a 'state model'. These means that based on incoming data from the device, the devices state is determined. Depending on the state, commands are activated, until a GPS FIX state is reached. The script does the following: 
* Sets the system date and time from the GPS device
* Processes and logs the relevant information if a FIX (position) is found, or records a NOFIX if no position is read
* Produces two sets of logs - one with essential positional information and another with more detailed metadata (e.g. number of satellites) 
* Deals with dropouts in data feed and unplugging/replugging of hardware
* Pipes lat/lon information to a `fifo pipe` for downstream processing linked with the audio software. Different sounds are played to indicate FIX/NOFIX statuses.  

### Data format

Data is logged in two text files (with comma separated values). 

**`gps.log` headers are:**

date: YYYY:MM:DD

time HH:MM:SS

latitude: in decimal degrees

longitude: in decimal degrees

**`adv_gps.log` headers are:**

date: YYYY:MM:DD

time: HH:MM:SS

latitude: in decimal degrees

longitude: in decimal degrees

altitude: in meters

num_sats: number of satellites fixed

hdop: horizontal dilution of precision

qi: quality indicator

code: indicates if there is a FIX or NOFIX