# Sensor Interface for turbididy, air pollution and thermometer

As the Raspberry Pi cannot on it's own read analogue voltages from the turbidity sensor, we use an Arduino to do this for us. As the Arduino is also capable of reading the other sensors, we use it as a hub to collect data to pass on the the Raspberry Pi. This also has the side effect of freeing up interfaces on the Pi to (for example) use more advanced GPS units.

We decided to use strip board to construct the sensor interface rather than design a bespoke PCB design for various reasons:

1. It allows a flexible circuit that can be modified to add new sensors later (as we ended up doing).
2. Other people following this guide can easily customise it to their needs. 
3. The tools and materials are easily obtainable.

## Tools required:

* Wire cutters/stripper
* Strip board track cutting tool (or small drill bit)
* Soldering iron and solder
* Heavy duty knife for trimming the strip board

## Ingredients:

* Strip board
* Indicator LED
* 3 4X1 pins
* 2 15X1 sockets 
* 1 10KΩ resistor
* 1 4.7KΩ resistor
* 2 100Ω resistors
* Thin insulated wire (can use same as in the 4 core cable)

## Instructions

1. Trim a 20X20 hole/track area of strip board
2. Cut the tracks as described in plan. The track numbers help to stay sane - this board has been flipped to show the underside.

![](https://github.com/fo-am/sonic-kayaks/raw/master/hardware/stripboard/cutting.png)

3. Solder components as indicated [the Fritzing project is here](https://github.com/fo-am/sonic-kayaks/raw/master/hardware/stripboard/turbid.fzz)

![](https://github.com/fo-am/sonic-kayaks/blob/master/hardware/stripboard/turbid_bb.png)

4. Insert Arduino nano into sockets (sockets means you can remove it and use it for other projects)
5. Program Arduino
6. Check output to serial monitor