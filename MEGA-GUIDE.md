# Sonic Kayak Manual

## Components

### Kayak

The Sonic Kayak system is designed to work with 'sit on top' kayaks, due to the availability of space to house extra cargo (such as electronics and speakers) on most models.

Also, a user will require a paddle and any desired safety equipment such as buoyancy aids and helmets.

### System Housing

Some of the electrical components used in the Sonic Kayak system require protection from the elements, especially in the marine environment.

The Bopla Bocube general purpose enclosure is a waterproof and dustproof plastic box used to house the electronics of the Sonic Kayak system. The box measures 271 x 170 x 90 mm and has a transparent lid that requires a flathead screwdriver to open.  

### Cable Glands [optional]   

Some sensors require cables to run from inside to outside the system housing, allowing contact with the marine environment, whilst keeping components inside the box dry. This can be achieved with cable glands.

An Index Marine DR1 gland can be attached to the side of the system housing. Holes of the required diameter can be drilled into the rubber, enabling a snug fit of the cable through the gland.

An Index Marine DG30 gland can be attached to the side of the system housing. One hole of the required diameter can be drilled into the rubber, and a vertical slit made with a craft knife (if required when the cable attachment is bigger than the cable).

### Electronics Frame

To ensure that electronic components within the system housing are organised and at lower risk of interference with each other, a plywood frame *[LINK]* was custom designed. The components of the rig can be cut from plywood or similar materials with a laser cutter.

The frame was designed to be easy to construct (no tools required), to make the system more visually appealing, and to keep the battery and GPS separate from other components.

### Raspberry Pi

The Raspberry Pi is a single board computer that can communicate with a variety of external components. The Sonic Kayak system uses a Raspberry Pi 3B.

The operating system and associated software is stored on a micro SD card. This can be [backed up and copied from other Sonic Kayak Systems](#reading-and-writing-sonic-kayak-system-images).

Area specific sound files and logs are stored on a USB stick, which has been formatted to work with Linux systems. [ADD GUIDE]

### Power Supply

The Sonic Kayak system is powered by a small USB battery. An Anker Astro E1 5200mAh device is used (the electronics frame is designed to fit this model). A short (~15 cm) micro USB to USB cable is used to connect the battery to the Raspberry Pi.

### GPS Module

Positional information is crucial to the Sonic Kayak system and therefore a reliable and accurate GPS unit is required. The ublox M8N chip (combined with a compass is used). This chip allows access to Galileo (the European network of positioning satellites) giving the possibility to connect to more satellites at a given time and in turn derive a more accurate position.

Some changes to the wiring are required to make the unit compatible with the Raspberry Pi [LINK].

To enable communication with the Galileo satellites, some [modification to the wiring](#modifying-gps-sensor-wiring) and [software configuration](#configuring-m8n-sensor-with-ublox-software).

### Temperature sensors

Two Waterproof DS18B20 sensors are connected to an Arduino adapter. Both sensors are wired into one adapter, which is then wired into the Raspberry Pi.

Modifications to make the sensors robust and to aid their positioning once in the water are required [LINK].

### Hydrophone

A DolphinEar DE-PRO balanced hydrophone is used with the Sonic Kayak System. An additional cable gland is required if this sensor is added [LINK].

### Pre-amp

???

## Configuration & Modification Guides

### Box & Fixtures

#### Fitting and Modifying the Index D1 Marine Gland

The gland comes with ~4 mm screws for fitting to a surface. However, as the box wall is thin, and the sharp ends of the screws would be protruding into the inside of the box. Therefore it is good to replace these with bolts (e.g. M4 x 16) allen cap bolts, nuts and washers. The flat heads of allen caps keep flush behind the rubber gasket.

1) Mark hole positions on outside of box (using the foam layer of the gland as a guide).

2) Drill holes.

3) Attach foam and plastic layers of the gland using the screws provided (as they will more easily go through the plastic in the side of the box, and in the process make them slightly bigger ready for the bolts).

4) One by one, remove the screws, and replace with the bolts. Don't fully tighten them until all bolts are in place.

5) Tighten nuts and washers on the inside of the box (with optional silicon sealant).

6) Freeze gland rubber before drilling, making it easier to keep the hole in one position. Ensure that holes in gland are > 8 mm from shroud edge, > 6 mm from another hole and no more than 1 mm bigger than the diameter of the cable.

7) When drilling its easiest to clamp the gland down onto some scrap wood and drill through, or have someone hold the rubber and move it up and down the spinning drill bit. Drilling through rubber takes time and it will take several passes to create a hole of the desired size.

8) At this stage, it is sensible to attach any modifications to the cables before feeding them through the gland. For example, for temperature sensors, protective tubing, weights and floats should be attached. Details of this can be found here [LINK].

9) Feed the cables through, using pliers if necessary, ensuring there is enough useable cable on the inside of the box to be attached to relevant components.  

10) Attach rubber gland and metal gasket to the plastic layer of the gland on the box with screws provided.

#### Fitting Deck Eye Plates

1) Mark holes (optionally using masking tape to draw on) on the two short edges of the box. Ensure that the height does not conflict with the wooden electronics mount.  

2) Drill holes <= 6 mm.

3) Optionally shorten the bolt, so that it doesn't protrude into the inside of the box.

4) Twist plate to screw into box, adding a bit of silicon sealant on the inside and outside.

### Raspberry Pi

#### Reading and Writing Sonic Kayak System images

The easiest way to set up the software on the Raspberry Pi is to copy an image of the operating system (Raspbian) and its associated software onto an SD card. To make a copy of an SD card onto a laptop/PC:

1) While running a Linux operating system, insert the micro SD card (with an SD card adapted) into the PC/Laptop.

2) Unmount any drives associated with the SD card.

3) `cd /dev` to see which devices are listed.

4) Physically remove the SD card from the machine and see which devices disappear.

5) Re-insert the SD card into the machine (unmount) - confirming the name of the drive that appears.

6) Run `sudo dd if=/dev/mmcblk0 of=name_of_image.img bs=5M`. Where `if` is the input file, `of` is the output file and `bs` is the bytesize for transfer.

7) Optionally run `gzip name_of_image.img` to store in a compressed format.

The process can be reversed. To copy an image from a laptop/PC onto an SD card:

1) Run `sudo dd if=name_of_image.img of=/dev/mmbclk0 bs=5M`.

### Temperature sensors

#### Adding protective tubing, weights and floats

In order to make the temperature sensors more robust in the marine environment, and also to help position them in the water column, some tubing has been cable tied to the sensor cables, leaving the metal end exposed. A 4oz lead fishing weight is cable tied to the end, and a spherical cork float cable tied to the cable, near where it enters the gland.

### GPS sensor

#### Modifying GPS sensor wiring

The GPS is connected to the RPi through a Serial UART connection. This means that the connectors need to be changed to 'servo' style pins so that they can be attached to the pins on the RPi.

To do this, the existing connector was snipped off, the wires stripped back and crimped with new connectors. Once all 4 connectors have been crimped, they can be pushed into a plastic 4x1 plug [red/black/yellow green] to plug into pins 4,6,8 & 10. These are 5V power, ground, UART Tx and UART Rx. Alternatively, cables can be soldered to header pins (we found that due to the thin wires, crimping sometimes didn't hold in place, although doubling them back on each other helps - to increase the thickness of the wire). Note that the GPS Rx goes to RPi Tx and vice versa.

#### Configuring M8N sensor with UBLOX software

Newer models of GNSS receiver such as the UBLOX NEO-M8N have the capability to receive positional information from more than one constellation of satellites. This increases the potential positional accuracy as more satellites can be utilised to resolve the position of the receiver. By default, this model is configured to work with GPS and GLONASS. However, it can also be modified to work with Galileo satellites.

1) The u-center software only runs on Windows operating systems and is the only possible way of configuring ublox GNSS receivers. Therefore one must find a way to connect the serial cables to the USB port on a laptop or PC running the software.

2) This can be done with a USB to serial cables such as the FTDI TTL-234X-5V-WE, which has a USB 2.0 connector at one end, and 6 bare cables at the other. Four of these cables match the cables found on the ublox reciever and should be connected as follows: PWR->PWR GND->GND RX->TX TX->RX. Header pins can be crimped onto these cables or soldered as preferred.

3) Once the receiver is connected to the USB cable, open the u-center software.

4) Set the connection to the correct COM port (pointing to the USB device) and set the baud rate to 9600. Now click connect.

5) Ideally be outside whilst doing this or have the receiver near a window so that some satellites can be seen.

6) Use View -> Text Console to see the incoming NMEA data from the receiver. If messages are incoming then this is confirmation that the wiring PWR/GND/Rx wiring is good.

7) Next, open the View -> Messages window. This allows the user to send commands to the Receiver. Lots of configuration can be performed within these menus. To test that the Tx wiring is correct, navigate to UBX-MON-VER and click 'Poll' to obtain this information. If the fields populate with the firmware version (i.e. 3.01) then the wiring is correct and you are able to send information to the receiver.

8) To enable Galileo satellites, remain in the Messages window and navigate to UBX-CFG-GNSS and tick the 'Enable' box for Galielo. Click the 'Send' button to action this change.

9) Next, navigate to UBX-CFG-NMEA and change the NMEA Mode to '4.1'. Again click the 'Send' button to action this.

10) Close the Messages window. You may be asked if you wish to save changes, say 'Yes' and on the following screen, ensure that 'Save current configuration' is selected and click 'Send'.

11) Leaving the receiver by a window or outside for a period of time (30mins-2hours?) should eventually result in the location of Galielo satellites.

12) Use the skyview plot on the main screen of u-centre to see which satellites are visible, and Galielo platforms will be labelled with a European flag.

## Ultimate Shopping List

1 x Sit on top kayak

1 x Paddle

1 x Bopla bocube box

1 x Index DR1 marine glands

4 x M4/16 flat cap allen head bolts, washers and nuts

1 x Raspberry Pi 3B+

1 x 16GB micro SD card

1 x 16GB USB Stick

2 x 4oz lead fishing weights

2 x Spherical cork floats

2 x Waterproof DS18B20 sensors

2 x Round deck eye plates with M6 threaded stud and nut

Cable ties

Cable crimps

Silicon sealant

## Ultimate Tools List

1 x cable crimper

1 x wire stripper

Various sized spanners

Various sized crosshead screwdrivers
