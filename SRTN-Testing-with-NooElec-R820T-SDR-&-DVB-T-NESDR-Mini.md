Info on NooElec R820T [here](http://www.nooelec.com/store/software-defined-radio/sdr-receivers/tv28tv2-sdr-dvb-t-usb-stick-set.html#.UwQTqnlS1dk).

Additional information which seems useful for Linux integration can be found [here](http://sdr.osmocom.org/trac/wiki/rtl-sdr). (And a [related page](http://rtlsdr.org/).)

Another potentially useful [source](http://superkuh.com/rtlsdr.html).

[More](http://ubuntuforums.org/showthread.php?t=2078342)

TEMP:
For the time being, I'm going to just dump links here so I can find them later -- I'll clean this up once (if?) I get it to work or conclude that it can't work..

http://git.linuxtv.org/media_build.git

http://www.linuxtv.org/wiki/index.php/RealTek_RTL2832U#Drivers

#### Editing the frequency range in SRTN program

The program defaults to around 1420.406 MHz, and for no good reason won't let you assign an arbitrary frequency too far off from that. After looking at the source briefly, I believe if you change the FREQUENCY fields in the `srt.cat` file, the frequency range will change. It definitely changes the displayed frequency on the GUI and on PS images made, but it is still unclear if it changes the frequency it is receiving behind the scenes, as the 'noise' pattern in the graph remains similar to the one observed at 1420 MHz (seen in picture below)

#### Dongle Recognition

As a note:

```shell
~$ lsusb
Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 003 Device 002: ID 0bda:2838 Realtek Semiconductor Corp. RTL2838 DVB-T
Bus 003 Device 003: ID 047d:1029 Kensington Mouse*in*a*Box Optical Elite
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 0ac8:c444 Z-Star Microelectronics Corp. 
Bus 001 Device 004: ID 0bda:0129 Realtek Semiconductor Corp. 
Bus 001 Device 005: ID 8087:07da Intel Corp. 
Bus 002 Device 003: ID 17ef:6018 Lenovo 
```

recognizes the device as a RTL2838 DVB-T, but cracking it open and looking at the chip, it is actually a RTL2832U.

I have read some indication that they may be synonymous, but it was something mentioned briefly so may not be accurate.


### Sample Output from SRTN when the USB Antenna is not Plugged in

![](http://i.imgur.com/t7xdvGQ.png)


### Sample Output from SRTN when the USB Antenna is Plugged in

none yet

### Sample Output from SRTN when the USB Antenna is not Plugged in with RF Emission from Microchip MRF89XAM8A

none yet