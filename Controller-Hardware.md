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

## Serial:
> ### Serial Console:
> Serial console is implemented with a serial plate. Existing systems use a LinkSprite RS232 shield that does not seem to still be available.  Consider [https://www.pishop.us/product/serial-hat-rs232/](https://www.pishop.us/product/serial-hat-rs232/) or similar. This device shows up as /dev/USB0.
> ### Serial Instruments:
> Serial instruments are hooked up through the [USBgear USB2-8COMi-TB](http://www.usbgear.com/USB2-8COMi-TB.html) eight port USB to serial expansion module. This creates /dev/ttyUSB1-8.
## USB:
The USB system is based on the [Plugable Technologies USB 2.0 7-PORT HUB](https://plugable.com/products/usb2-hub-ag7/). The Hub provides power to the RPi through a micro-USB port.

> ### RPi onboard USB ports:
> * USB Hub
> ### USB Hub ports:
> * RPi power
> * Serial expansion module
> * LCD screen
> * Tension Monitor
> * Power Monitor (external USB connector)
> * Keyboard/Mouse when necessary

## Bulkheads, Connectors & Pinouts
We have chosen bulkheads from Souriau in 3, 4 and 6 (two genders) pins.
|  Function        |  Conductors   |  Wire Size   |  Bulkhead PN   |  Plug   |  Notes |
| ---              | ---           | ---          | ---            | ---     | ---    |
|  Power           | 3 (2 + chassis ground) | 16        |  UTS7103P , RC16M23D28 x3 (sock)  |  UTS6JC103P, RM16M23D28 x3 (pin)   |  12 VDC (fused) and Ground.   |
|  Motor Control   | 3 (2 + chassis ground) |  16 |  UTS7103P, RM16M23D28 x3 (pin) |  UTS7103S, RC16M23D28 x3 (sock) |   |
|  Motor Encoder   |  4 |  22 |  UTS78E4P   |  UTS6JC8E4S |  +5VDC, gnd, Quadrature channel A, Quadrature Channel B to Motor Controller   |
|  Top Switch      |  4 |  22 |  UTS78E4P | UTS6JC8E4S |  +12VDC. Gnd, NO ,NC to Motor controller   |
|  GPS port        |  4   |  22   |  UTS78E4P,  UTS8DCG (cap)  | UTS6JC8E4S |  + 5 VDC. Gnd, TX, RX   |
|  Current Sense   |  4 |  22 |  UTS78E4P |  UTS6JC8E4S |  +5VDC, Gnd, Current 1 (AI), Current 2 (AI)   |
|  Console         |  4 |  22 |  UTS78E4S |  UTS6JC8E4P  |  Plug is internally wired and used as a cap  |
|  Manual winch control |  4 |  22 |  UTS78E4P |  UTS6JC8E4S |  +5VDC, Gnd, Up, Down (DI)   |
|  Sonde           |  6 (5 used)   |  22   |  UTS710E6S |  UTS6JC8E6P,   |  +12V Regulated, Ground, Rx, Tx, RS232 ground   |
|  Wind            |  6 (5 used) |  22   |  UTS710E6S  |  UTS6JC8E6P  |  +12V Regulated, Ground, Rx, Tx , RS232 ground. |
|  Depth           |  6 (4 used)   |  22   |  UTS710E6S  |  UTS6JC8E6P  |  +12V, Ground, Rx, RS232 ground |
|  ISCO            |  6 (5 used) |  22 |  UTS710E6S , UTS10DCG (cap)  |  UTS6JC8E6P  |  +12V to switch relay, Ground, Rx, Tx, RS232 ground |
|  LISST           |  6 (5 used) |  22 |  UTS710E6S , UTS10DCG (cap)  |  UTS6JC8E6P  |  +12V to switch relay, Ground, Rx, Tx, RS232 ground |
|  Future RS232 device |  6   |  22   |  UTS710E6S  |  UTS6JC8E6P  |  +12V, +12Vreg, Ground, Rx, Tx, RS232 ground |
|  ADCP            |  6 reverse polarity   |  ?? |  UTS710E6P,  UTS10DCG (cap)   |  UTS6JC8E6S  |  +24 - 48VDC, Ground, Rx+, Rx-, Tx+, Tx- (have one set)   |
|  Communications Antenna | coax |  Type-N |  Pasternack PE9128  |  Citrus Cables NSPR100 18" N to SMA male R.A.    |  PE9090 N-Male to TNC female for adapting some small on hand antennas.  |
|  Diversity Antenna |  coax |  Type-N |  Pasternack PE9128  |  Citrus Cables NSPR100 18" N to SMA male R.A.    |   |
|  USB 1           |  USB   |   |  Bulgin PX0848/A  |  PX0711 cap or PX0852 flash drive cover |  For connecting camera, etc   |
|  USB 2           |  USB |   |  Bulgin PX0848/A   |  PX0711 cap or PX0852 flash drive cover   |  For connecting memory stick, etc   |
|  USB 3*          |  USB |   |  Bulgin PX0848/A   |  PX0711 cap or PX0852 flash drive cover |   |
|  Ethernet *      |  Ethernet |   |  Bulgin PX0833 |  PX0711 cap or  |  Connecting networked devices. |
\* Not on older boxes

### Bulkhead Pin outs & color:
| Function       | Bulkhead Type      | 
| ---            | ---                |
| Power          | 3 conductor Female |
| Motor          | 3 conductor Male   |
| Sensor         | 4 Conductor Female |
| Serial Console | 4 Conductor Male   |
| RS232          | 6 Conductor Female |
| RS422          | 6 Conductor Male   |

Note that B and D are shorted when serial console loop back plug is in place. When external cord is used, pin 4 is not used.

#### Inside the box:
* Digital Outputs are blue 22ga
* Analog Inputs are yellow 24ga
* Secondary Digital Inputs are blue 24 or grey 22

Note that the wire colors and sizes in factory supplied slip ring connectors and assembled connectors differs.

