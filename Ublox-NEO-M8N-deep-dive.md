Need to figure out why these all broke at once... two options I can think of both based on corruption from unplugging the power repeatedly to get bluetooth working (which is another issue entirely):

* they switched to binary mode
* the baud rate changed on the NMEA messages 

Either way, power cycling them did not work - but they were back to normal after a weekend of being switched off. I think this discounts some corruption to the internal eeprom configuration, as it would have stayed broke. Perhaps some hot/cold reset thing - need to look into that.

Looking at normal messages I noticed this burst of binary mixed with the NMEA data:

```��SH����*�Ib��b��b��b���bb��b��b���bb��b��b���b��b��b��b���bb�R�
դ@�
��*�i)SI
            �S	�b��b��b��b���b��b��b��b���bb��bb���bb�R�դ��
��*��)�i)Si���i�I�)ӓ���b��b���bb�R��j�D���ԕ))		��SjRD:uje�)b�b��b�R��jDD:�u�������	S�ʊ�r��b��r���j�D�ʊE�	�b��b��b
9QMQQUM�=-���j��$GNRMC,090911.00,V,,,,,,,030919,,,N,V*1B

^[[?62;c$GNVTG,,,,,,,,,N*2E

$GNGGA,090911.00,,,,,0,04,5.44,,,,,,*49

$GNGSA,A,1,16,10,20,21,,,,,,,,,10.12,5.44,8.53,1*3D

$GNGSA,A,1,,,,,,,,,,,,,10.12,5.44,8.53,2*39

$GNGSA,A,1,,,,,,,,,,,,,10.12,5.44,8.53,3*38

$GPGSV,4,1,15,07,21,296,27,08,44,290,,10,45,120,29,11,07,256,,0*65
```

The chunk at the top looks very much like the screenshot of the crap coming out of the GPS on the Pi - so this indeed looks like UBX format binary was turned on.

So - how to tweak the GPS unit from Linux without the proprietary tool, and hopefully Raspbian - so we can write some scripts that reset them?

* [ublox official low level docs](https://www.u-blox.com/sites/default/files/products/documents/u-blox8-M8_ReceiverDescrProtSpec_%28UBX-13003221%29_Public.pdf)

# gpsctl

Seems like you can use [gpsctl to send byte strings to the GPS receiver](https://portal.u-blox.com/s/question/0D52p00008HKDG6CAP/how-do-i-configure-a-ublox7-usb-gps-in-linux) - but the spec is massive and this is a confusing way to approach things....

# ubxtool to the rescue?

* [ubxtool](https://fossies.org/linux/gpsd/ubxtool)
* [ubxtool manpage](https://www.mankier.com/1/ubxtool)

This seems like it should be part of gps-clients package, but isn't. Luckily it's just a python script with minimal dependancies so it seems to run ok on Ubuntu - getting serial write timeouts on Pi via UART though.

Let's try "Poll Enabled Constellations" from the manpage (on ubuntu laptop with gps plugged into USB):

    $ ./ubxtool -p CFG-GNSS -f /dev/ttyUSB0 

returns:

    ubxtool: poll CFG-GNSS
    sent:
    UBX-CFG-GNSS:
    Poll request
    
    UBX-CFG-GNSS:
     msgVer 0  numTrkChHw 32 numTrkChUse 32 numConfigBlocks 7
      gnssId 0 TrkCh  8 maxTrCh 16 reserved 0 Flags x01010001
       GPS L1C/A enabled
      gnssId 1 TrkCh  1 maxTrCh  3 reserved 0 Flags x01010001
       SBAS L1C/A enabled
      gnssId 2 TrkCh  4 maxTrCh  8 reserved 0 Flags x01010001
       Galileo E1 enabled
      gnssId 3 TrkCh  8 maxTrCh 16 reserved 0 Flags x01010000
       BeiDou B1I 
      gnssId 4 TrkCh  0 maxTrCh  8 reserved 0 Flags x03010000
       IMES L1 
      gnssId 5 TrkCh  0 maxTrCh  3 reserved 0 Flags x05010001
       QZSS L1C/A enabled
      gnssId 6 TrkCh  8 maxTrCh 14 reserved 0 Flags x01010001
       GLONASS L1 enabled
    
    UBX-ACK-ACK:
     ACK to Class x6 (CFG) ID x3e (GNSS)`

Lets try breaking them in a similar manner...

Switch it to binary

    $ ./ubxtool -e BINARY -f /dev/ttyUSB0 


    ubxtool: enable BINARY
    sent:
    UBX-CFG-MSG:
     Rate set: Class x1 (NAV) ID x4 (DOP) Rate:1
    
    sent:
    UBX-CFG-MSG:
     Rate set: Class x1 (NAV) ID x6 (SOL) Rate:1
    ...

and a ton of other config...

If we cat the GPS device now, it terminates the stream immediately - as it is presumably sending a byte sequence interpreted as end of file...? This happens after any command sent... it seems the state is modified but needs saving as power cycling resets everything...

Ah ok - so you set up your config, e.g:

```
$ ./ubxtool -d NMEA -f /dev/ttyUSB0
$ ./ubxtool -e BINARY -f /dev/ttyUSB0
$ ./ubxtool -p SAVE -f /dev/ttyUSB0 
```

Turn off NMEA, turn on binary messages and save the config - power cycle then:

```
cat /dev/ttyUSB0 
u�b�b9��b��b)�b�L�b0��Ji

                                 �
>*

$ cat /dev/ttyUSB0 
vܵb�Ri
      ���C
�
 �MK����\�����������bpVi
                            ���C
�ϵbXZi
       ���C
��bC��b���b��b�ii
                      ���D
	*�b�mi
               ���D
v�b0��qi

           �
>*

$ cat /dev/ttyUSB0 
���b���b>��b����Y�����
Q/�b>2�b噵b0�5j

                   �
```

Not quite the same behavior but the byte sequences seem to have a similar pattern... lets try the reverse - turning off all binary messages:

```
$ ./ubxtool -e NMEA -f /dev/ttyUSB0
$ ./ubxtool -d BINARY -f /dev/ttyUSB0
$ ./ubxtool -p SAVE -f /dev/ttyUSB0 
```

That seems to work, no longer any binary mixed in. We could do this to repair the GPS from a laptop during an event at least.

## Detective work

What are the binary messages we were getting that also appear sporadically with the mixed NMEA/binary data? It seemed that we were only getting these repeatedly and no NMEA at all. The string "jRD:" appears a lot in these, so must represent something we can look for - or rather the bytes in hexadecimal these characters represent: "6a 52 44 3a".

Not getting much on what these could mean - but reading up more on the UBX message format:

| Header ("sync chars") | Message class | Message ID | Length  | Payload | Checksum |
|-----------------------|---------------|------------|---------|---------|----------|
| 0xb5 0x62             | 1 byte        | 1 byte     | 2 bytes | N bytes | 2 bytes  |

0x62 is 'b' in ascii - so all the "�b" bits are probably the headers of individual UBX messages.