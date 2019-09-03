Need to figure out why these all broke at once... two options I can think of both based on corruption from unplugging the power repeatedly to get bluetooth working (which is another issue entirely):

* they switched to binary mode
* the baud rate changed on the NMEA messages 

Either way, power cycling them did not work - but they were back to normal after a weekend of being switched off. I think this discounts some corruption to the internal eeprom configuration, as it would have stayed broke. Perhaps some hot/cold reset thing - need to look into that.

So - how to tweak them from Linux without the proprietary tool, and hopefully Raspbian - so we can write some scripts that reset them?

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


```ubxtool: enable BINARY
sent:
UBX-CFG-MSG:
 Rate set: Class x1 (NAV) ID x4 (DOP) Rate:1

sent:
UBX-CFG-MSG:
 Rate set: Class x1 (NAV) ID x6 (SOL) Rate:1

sent:
UBX-CFG-MSG:
 Rate set: Class x1 (NAV) ID x20 (TIMEGPS) Rate:1

sent:
UBX-CFG-MSG:
 Rate set: Class x1 (NAV) ID x32 (SBAS) Rate:10

sent:
UBX-CFG-MSG:
 Rate set: Class x1 (NAV) ID x30 (SVINFO) Rate:10

sent:
UBX-CFG-MSG:
 Rate set: Class x1 (NAV) ID x35 (SAT) Rate:0

UBX-ACK-ACK:
 ACK to Class x6 (CFG) ID x1 (MSG)

UBX-ACK-ACK:
 ACK to Class x6 (CFG) ID x1 (MSG)

UBX-ACK-ACK:
 ACK to Class x6 (CFG) ID x1 (MSG)

UBX-ACK-ACK:
 ACK to Class x6 (CFG) ID x1 (MSG)

UBX-ACK-ACK:
 ACK to Class x6 (CFG) ID x1 (MSG)

UBX-ACK-ACK:
 ACK to Class x6 (CFG) ID x1 (MSG)

UBX-NAV-SOL:
  iTOW 205274000 fTOW -81060 week 2069 gpsFix 3 flags xdd
  ECEF X 407739346 Y -36374075 Z 487480906 pAcc 3192
  VECEF X -17 Y 6 Z -10 sAcc 40
  pDOP 330 reserved1 3 numSV 6 reserved2 215800

UBX-NAV-SVINFO:
 iTOW:205274000 ms, numCh:16 globalFlags:4
  chn   9 svid   7 flags 0x04 quality 0x4 cno 15 elev  21 azim 300 prRes      0
   orbitAvail 
  chn   4 svid   8 flags 0x04 quality 0x1 cno  0 elev  41 azim 288 prRes      0
   orbitAvail 
  chn   3 svid  10 flags 0x0d quality 0x4 cno 15 elev  42 azim 124 prRes    626
   svUsed orbitAvail orbitEph 
  chn  14 svid  11 flags 0x04 quality 0x1 cno  0 elev   4 azim 254 prRes      0
   orbitAvail 
  chn   6 svid  13 flags 0x04 quality 0x1 cno  0 elev   2 azim  12 prRes      0
   orbitAvail 
  chn  13 svid  15 flags 0x04 quality 0x1 cno  0 elev   5 azim  44 prRes      0
   orbitAvail 
  chn  21 svid  16 flags 0x0d quality 0x7 cno 34 elev  54 azim 170 prRes    -96
   svUsed orbitAvail orbitEph 
  chn 255 svid  18 flags 0x04 quality 0x0 cno  0 elev  16 azim 234 prRes      0
   orbitAvail 
  chn  10 svid  20 flags 0x0d quality 0x4 cno 11 elev  45 azim  85 prRes    584
   svUsed orbitAvail orbitEph 
  chn   1 svid  21 flags 0x0d quality 0x4 cno 26 elev  31 azim  60 prRes   -781
   svUsed orbitAvail orbitEph 
  chn   0 svid  26 flags 0x0d quality 0x4 cno 15 elev  26 azim 161 prRes    869
   svUsed orbitAvail orbitEph 
  chn   2 svid  27 flags 0x04 quality 0x1 cno  0 elev  81 azim 327 prRes      0
   orbitAvail 
  chn  11 svid  30 flags 0x0d quality 0x4 cno 19 elev  10 azim 329 prRes   -125
   svUsed orbitAvail orbitEph 
  chn   7 svid 120 flags 0x14 quality 0x1 cno  0 elev  32 azim 193 prRes      0
   orbitAvail unhealthy 
  chn   8 svid 123 flags 0x04 quality 0x1 cno  0 elev  23 azim 136 prRes      0
   orbitAvail 
  chn   5 svid 136 flags 0x04 quality 0x1 cno  0 elev  32 azim 167 prRes      0
   orbitAvail 

UBX-NAV-DOP:
  iTOW 205274000 gDOP 360 pDOP 330 tDOP 145 vDOP 295
  hDOP 148 nDOP 85 eDOP 121

UBX-NAV-TIMEGPS:
  iTOW 205274000 fTOW -81060 week 2069 leapS 18 valid x7 tAcc 43

UBX-NAV-SBAS:
 iTOW 205274000 geo 136 mode x1 sys 1 service x6 cnt 15 reserved0 0 0 0
  svid  16 flags x0080 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  26 flags x0080 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid   7 flags x0000 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid   8 flags x0000 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  21 flags x0080 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  10 flags x0080 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  20 flags x0080 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  27 flags x0000 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  30 flags x0080 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  13 flags x0000 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  11 flags x0000 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid  15 flags x0000 udre x0e svSys  16 svService  1 reserved2 0
   prc   0 reserved3 0 ic   0
  svid 136 flags x0000 udre x0e svSys   1 svService  6 reserved2 0
   prc   0 reserved3 0 ic   0
  svid 120 flags x0000 udre x0e svSys 255 svService  8 reserved2 0
   prc   0 reserved3 0 ic   0
  svid 123 flags x0000 udre x0e svSys   1 svService 14 reserved2 0
   prc   0 reserved3 0 ic   0

UBX-NAV-SOL:
  iTOW 205275000 fTOW -80976 week 2069 gpsFix 3 flags xdd
  ECEF X 407739390 Y -36373994 Z 487480845 pAcc 3216
  VECEF X -4 Y 27 Z -20 sAcc 93
  pDOP 330 reserved1 3 numSV 6 reserved2 215800

UBX-NAV-DOP:
  iTOW 205275000 gDOP 360 pDOP 330 tDOP 145 vDOP 295
  hDOP 148 nDOP 85 eDOP 121

UBX-NAV-TIMEGPS:
  iTOW 205275000 fTOW -80976 week 2069 leapS 18 valid x7 tAcc 44

UBX-NAV-SOL:
  iTOW 205276000 fTOW -80890 week 2069 gpsFix 3 flags xdd
  ECEF X 407739375 Y -36373931 Z 487480720 pAcc 3233
  VECEF X -5 Y 20 Z -21 sAcc 82
  pDOP 331 reserved1 3 numSV 5 reserved2 215800

UBX-NAV-DOP:
  iTOW 205276000 gDOP 361 pDOP 331 tDOP 145 vDOP 295
  hDOP 150 nDOP 86 eDOP 123

UBX-NAV-TIMEGPS:
  iTOW 205276000 fTOW -80890 week 2069 leapS 18 valid x7 tAcc 44

UBX-NAV-SOL:
  iTOW 205277000 fTOW -80804 week 2069 gpsFix 3 flags xdd
  ECEF X 407739357 Y -36373970 Z 487480700 pAcc 3258
  VECEF X -10 Y 7 Z -18 sAcc 48
  pDOP 331 reserved1 3 numSV 5 reserved2 215800

UBX-NAV-DOP:
  iTOW 205277000 gDOP 361 pDOP 331 tDOP 145 vDOP 295
  hDOP 150 nDOP 86 eDOP 123

UBX-NAV-TIMEGPS:
  iTOW 205277000 fTOW -80804 week 2069 leapS 18 valid x7 tAcc 44

UBX-NAV-SOL:
  iTOW 205278000 fTOW -80719 week 2069 gpsFix 3 flags xdd
  ECEF X 407739373 Y -36373959 Z 487480655 pAcc 3285
  VECEF X 5 Y 16 Z -29 sAcc 76
  pDOP 331 reserved1 3 numSV 5 reserved2 215800

UBX-NAV-DOP:
  iTOW 205278000 gDOP 361 pDOP 331 tDOP 145 vDOP 295
  hDOP 150 nDOP 86 eDOP 123

UBX-NAV-TIMEGPS:
  iTOW 205278000 fTOW -80719 week 2069 leapS 18 valid x7 tAcc 44

UBX-NAV-SOL:
  iTOW 205279000 fTOW -80634 week 2069 gpsFix 3 flags xdd
  ECEF X 407739384 Y -36373996 Z 487480673 pAcc 3294
  VECEF X 7 Y 16 Z -31 sAcc 74
  pDOP 331 reserved1 3 numSV 5 reserved2 215800

UBX-NAV-DOP:
  iTOW 205279000 gDOP 361 pDOP 331 tDOP 145 vDOP 295
  hDOP 150 nDOP 86 eDOP 123

UBX-NAV-TIMEGPS:
  iTOW 205279000 fTOW -80634 week 2069 leapS 18 valid x7 tAcc 45

UBX-NAV-SOL:
  iTOW 205280000 fTOW -80547 week 2069 gpsFix 3 flags xdd
  ECEF X 407739352 Y -36374049 Z 487480667 pAcc 3320
  VECEF X -6 Y 3 Z -21 sAcc 45
  pDOP 331 reserved1 3 numSV 5 reserved2 215800

UBX-NAV-DOP:
  iTOW 205280000 gDOP 361 pDOP 331 tDOP 145 vDOP 295
  hDOP 150 nDOP 86 eDOP 123

UBX-NAV-TIMEGPS:
  iTOW 205280000 fTOW -80547 week 2069 leapS 18 valid x7 tAcc 45```

If we cat the GPS device, it terminates the stream immediately - as it will presumably most often send a byte sequence interpreted as end of file... However if we power cycle the GPS we get a burst of binary and then NMEA messages mixed in:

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

$GPGSV,4,1,15,07,21,296,27,08,44,290,,10,45,120,29,11,07,256,,0*65```

The chunk at the top looks very much like the screenshot of the crap coming out of the GPS on the Pi - so this indeed looks like UBX format binary was turned on. Not sure why I can't turn off NMEA though.

