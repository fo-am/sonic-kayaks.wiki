## About

The Sonic Kayaks system has been run successfully on both RPi 2 + 3. 

# Software setup

![](https://github.com/fo-am/sonic-kayaks/raw/master/hardware/software.png)

The system is a mix of different scripts communicating mostly over [OSC network messages](https://en.wikipedia.org/wiki/Open_Sound_Control). This allows parts of the system to be restarted and shut down (such as the audio or GPS subsystems) easily to allow hotplugging of devices, or cope with bluetooth range problems. This means that the system will always be recording sensor data from the devices that are working.

# Creating images of Sonic Kayak software system

Backups of the micro SD cards used with the Raspberry Pi can be made with native Linux tools. This can be done on a regular basis as a way of keeping track of the software configurations on the Raspberry Pi. It is especially useful during hardware development.  

1) While running a Linux operating system, insert the micro SD card (with an SD card adapted) into the PC/Laptop.
2) Unmount any drives associated with the SD card.
3) `cd /dev` to see which devices are listed.
4) Physically remove the SD card from the machine and see which devices disappear.
5) Re-insert the SD card into the machine (unmount) - confirming the name of the drive that appears.
6) Run `sudo dd if=/dev/mmcblk0 of=sonic_kayak_19_05_28.img bs=5M`. Where `if` is the input file, `of` is the output file and `bs` is the bytesize for transfer. 
7) Optionally run `gzip sonic_kayak_19_05_28.img` to store in a compressed format. 

### Reversing the above process

1) Run `sudo dd if=sonic_kayak_19_05_28.img of=/dev/mmbclk0 bs=5M`. 

### Underclocking

To reduce the power draw of the Pi, the CPU can be underclocked. This also reduces the amount of heat produced (the system gets hot in the waterproof housing when in operation. Underclocking can be achieved with...

`???`
