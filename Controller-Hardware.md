## Raspberry Pi Board Stack
The following board stack incorporates all five boards with applicable connectors:

* Layer 4:  RS232/GPIO Shield for Raspberry Pi V3.0 | Serial Console
* Layer 3:  [DAQCplate](http://pi-plates.com/product/daqcplate/) Digital Inputs, Outputs, Analog Inputs
* Layer 2:  [RELAYplate](http://pi-plates.com/relayr1/) Relays to Control Power to Instruments
* Layer 1:  Raspberry Pi 3 CPU
* Layer 0 : CASEplate bottom with added DIN rail attachment

## Relays:
Relays are needed to turn on power to instruments, modem, and main power. Both modem and main power should be normally closed (NC).
> ### Pi-Plates:
> Each [Pi-plate](http://pi-plates.com/) [RelayPlate](http://pi-plates.com/relayr1/) supports seven normally open (NO) relays. 
> ### NC relays:
> Using relay boards with 2 relays which are configured as NC and take 5v inputs. These relays are driven by DAQ board (Layer 3).

Motor Controller reset.

The motor controller is reset by a pin pulled to ground. This could be done with a NO relay or GPIO.

https://www.pishop.us/product/serial-hat-rs232/
## Serial:
> ### Serial Console:
> Serial console is implemented with a serial plate. Existing systems use a LinkSprite RS232 shield that does not seem to still be available.  Consider [https://www.pishop.us/product/serial-hat-rs232/](https://www.pishop.us/product/serial-hat-rs232/) or similar. This device shows up as /dev/USB0.
> ### Serial Instruments:
> Serial instruments are hooked up through the [USBgear USB2-8COMi-TB](http://www.usbgear.com/USB2-8COMi-TB.html) eight port USB to serial expansion module. This creates /dev/ttyUSB1-8.
## USB:
The USB system is based on the [Plugable Technologies USB 2.0 7-PORT HUB](https://plugable.com/products/usb2-hub-ag7/). The Hub provides power to the RPi through a micro-USB port.

RPi onboard USB ports:

USB Hub

Serial expansion module

USB Hub ports:

RPi power

Keyboard/Mouse when necessary

Tension Monitor

Power Monitor

RTC:
The RPi3 does not have a RTC, but can get time through the network or the GPS. Based on [this post](https://www.lammertbies.nl/comm/info/GPS-time.html), to configure ntpd to set the clock based on gpsd add the following to /etc/ntp.conf:

NEEDS TO BE TESTED.

# Read the rough GPS time from device 127.127.28.0

# Read the accurate PPS time from device 127.127.28.1

server 127.127.28.0 minpoll 4 maxpoll 4

fudge 127.127.28.0 time1 0.535 refid GPS

server 127.127.28.1 minpoll 4 maxpoll 4 prefer

fudge 127.127.28.1 refid PPS

Note that "fudge" is an actual ntpd command.

Overview of RPi IO pins: