# Wireless Atari type joysticks for retro computers

My article about how to make a wireless mouse/joystick for Amiga500 retro computer is published in [Skrolli](https://www.skrolli.fi/) magazine (Issue 4 / 2017). This page provides additional material of more or less successful designs of retro / DIY wireless controllers that I have created so far. The contents require some understanding of basic electronics, embedded systems and the C programming language. 

The original idea was to demonstrate a _simple_ design for wireless controller, for example digital Atari type joystick, based on the [XBee](https://www.digi.com/xbee) wireless radios. XBee radios feature a set of I/O pins that can be programmed to automatically detect a change in the pin state (i.e. high / low) and transmit the state over the network to a receiver radio, that then copies the state to an corresponding output pin. This is called [Line passing](https://www.digi.com/resources/documentation/Digidocs/90001506/reference/r_io_line_passing.htm?TocPath=I%2FO%20support%7CI%2FO%20line%20passing%7C_____0) that is available only for XBee model S2C radios (AFAIK). 

Now, it is only needed to connect the joystick connector (typically 9pin D-Sub) output pins as inputs for a transmitter radio. In the receiving side, just connect the corresponding radio output pins into the Amiga500 joystick port. So, this design is rather simple as no programming or microcontroller needed, just create the PCBs and [configure the radios](http://www.digi.com/blog/wp-content/uploads/2015/08/Screen-Shot-2015-08-21-at-9.29.24-AM.png) for line passing. Line passing with XBee radios has been used previously with DIY joysticks, but the magazine article shows how to use this feature easily with existing Amiga 500 (tank) mouses or retro joysticks, such as beloved TAC-2. (Please note, as discussed in the article, that the idea does not work very well with mouses due to required pin sampling rate but with joysticks the idea is more useful.)

### About the designs

The selected components used in the prototypes below are based on whatever suitable components the local electronics store has at stock and whatever default values the datasheets suggest. Thus the designs could be improved. 

The DB9 joystick connector pinout varies slightly between retro computers. For example the pin 5, unused with Amiga, is used as a button with Atari ST computers. 

Concerning the used level converters (5V <-> 3.3V) a simple transistor based [BOB-12009](https://www.sparkfun.com/products/12009) was selected that uses very little amount of power.  Of course, some other ICs for example in the 74-series are suitable as level converters, but require additional control lines and consume significantly more power (e.g. around 20mA). 

The generic XBee pinout,  that is utilized throughout this document, is shown [here](http://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/XBee/XBee_PinOut.png). 

The PCB schematics and layouts are created with [Fritzing](http://fritzing.org/home/). 

## Transmitter for Amiga controllers

The files for this design can be found in this repository in the directory [transmitter](https://github.com/t33bu/wireless-amiga-joystick/tree/master/transmitter). 

The transmitter basically connects a controller (mouse / joystick) through male DB9 connector to the XBee radio. One pin mapping for Amiga computers is shown below, but the joystick lines can be generally connected to any XBee I/O pins. The joystick pinout may be slightly different for different retro computers.  

![Pin mapping](https://github.com/t33bu/wireless-amiga-joystick/blob/master/transmitter/pin-mappings.png)
 
Amiga joysticks utilize 5V voltage, when DIY joysticks can use any voltage available. The XBee radio operates with 3.3V. Therefore, two 4-channel level converters are utilized in the PCB to connect the six lines with different voltages of the radio and joystick. For this the board needs 5V and 3.3V regulators when assuming 9V battery as the power supply. A power switch is of course useful..

![Sender PCB](https://github.com/t33bu/wireless-amiga-joystick/blob/master/transmitter/transmitter-pcb-schema.png)

A transmitter prototype is connected to retro Tac-2 joystick. 

![TAC-2 proto](https://github.com/t33bu/wireless-amiga-joystick/blob/master/transmitter/transmitter-tac-2.png)

## Receiver for Amiga 500

The files for this design can be found in the directory [receiver](https://github.com/t33bu/wireless-amiga-joystick/tree/master/receiver).

The following pin mappings are used to connect the XBee output pins into the Amiga 500 controller ports (CN1 or CN2). Note that other Atari-type joysticks may use slightly different pinout.

![Pin mappings](https://github.com/t33bu/wireless-amiga-joystick/blob/master/receiver/pin-mappings.png)

Female DB9 connector connects the board to the Amiga ports, which also provide power for the board. Maximum output is 50mA, which is quite enough for the XBee radio that uses ~30mA for receiving. CN port voltage is 5V, therefore a 3.3V regulator is needed for the radio and the other side of BOB-12009 level converters.

![Receiver PCB](https://github.com/t33bu/wireless-amiga-joystick/blob/master/receiver/receiver-pcb-schema.png) 

A receiver proto connected to Amiga 500. 

![Amiga receiver](https://github.com/t33bu/wireless-amiga-joystick/blob/master/receiver/receiver_proto.png)

## Analog DIY joystick

The files for this design can be found in the directory [analog-diy](https://github.com/t33bu/wireless-amiga-joystick/tree/master/analog-diy).

Ok.. why stop with digital joysticks? Using a microcontroller (MCU) enables to use analog DIY joysticks with the good old Amiga 500 and provides a platform for additional features. More of that later..

This design uses ATtiny841 microcontroller to read the analog joystick inputs. Analog joysticks output the position of the stick with changing voltage along the x- and y-axes, from ground to VCC, which needs to be sampled by AD converter (ADC) to detect the stick position. In a way, the voltages give the coordinates of the position. 

The ADC simply translates the voltages into numbers that are converted to digital signals _up, down, left, right_. With 8-bit ADC (used in the design) you see the voltages vary between the scale 0...255. Now, the idle position of the joystick is somewhere in the middle of the scale. The same goes with the y-axis. (Analog joysticks often contain potentiometers that can be used to modify the position voltages.) 

Below are shown the schematics for a analog joystick board that uses the ATtiny841 MCU to read the stick position and convert the signals to digital representation. ATtiny841 was selected due to small size (as a SMD component) and for having just enough I/O pins. 

![PCB](https://github.com/t33bu/wireless-amiga-joystick/blob/master/analog-diy/analog-diy-pcb-schema.png)

ATTiny841 pinout can be seen [here](https://github.com/SpenceKonde/ATTinyCore/blob/master/avr/extras/Pinout_x41.jpg). To **connect the radio to the MCU**, following pins are connected. MCU pins PA5-PA2 provide the joystick position digital signal to the radio. The MCU ADC and radio require a reference voltage for sampling the inputs that is provided through pins AREF (MCU) / VREF (XBee). Lastly, power and RESET pins are provided for the MCU and radio. MCU uses its internal clock (1MHz) for operation, thus no external clock is considered nor MCU fuses need to be modified.

To **connect an analog joystick**, such as common thumb joystick, to the board you need to connect 5 pins: VCC, ground, X-axis, Y-axis and button. The connector "joystick" connects the pins followingly: 
* Button (the upmost pin) directly to the radio input pin (DIO5) that is designated as the button pin
* Next two pins are the position pins that are connected to the MCU I/O pins (PA6 and PB2, aka ADC channels 6 and 8)
* Rest two pins provide VCC and ground for the joystick

The connector in the bottom is the **power supply and programming interface** for the MCU (to give a possibility for future improvements). This connector reuses some of the radio and MCU I/O pins for programming through MOSI (PA6), MISO (PA5 / DIO1), SCK (PA4 / DIO2) and RESET pins. Also it provides serial output through pin TXD0 for debugging purposes.

The images below show a working prototype. (Yes, it's rather ugly but actually fits well in my  hand..) Thumb joystick is connected through an off-the-shelf breakout board. In this prototype, power is provided by a button cell (CR2032), shown on the left side of the box. This solution could be better as this battery has only a small capacity, around 200mAh, and the battery can't be changed without opening the box. 

![Analog DIY prototypes](https://github.com/t33bu/wireless-amiga-joystick/blob/master/analog-diy/analog-diy-proto.png)