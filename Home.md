# Wireless Atari-type retro joysticks

My article about how to make a wireless mouse/joystick for Amiga500 retro home computer is published in the [Skrolli](https://www.skrolli.fi/) magazine (Issue 4 / 2017). This page provides additional material of more or less successful designs of retro / DIY wireless controllers that I have created so far. The contents require some understanding of embedded systems and the C programming language. 

The original idea was to demonstrate a _simple_ design for wireless controller, for example digital Atari type joystick, based on the [XBee](https://www.digi.com/xbee) wireless radios. XBee radios feature a set of I/O pins that can be programmed to automatically detect a change in the pin state (high / low) and transmit the state over to a receiver radio, that then copies the state to an corresponding output pin. That is called [Line passing](https://www.digi.com/resources/documentation/Digidocs/90001506/reference/r_io_line_passing.htm?TocPath=I%2FO%20support%7CI%2FO%20line%20passing%7C_____0) that is available only for XBee model S2C radios (AFAIK). 

Now, you only need to connect the controller connector (typically 9pin D-Sub) output pins as inputs for a transmitter radio. In the receiving side, just connect the corresponding radio output pins into the Amiga500 joystick port. So, no microcontroller or any programming needed, just configure the radios to transmit I/O pin state changes over the network. Line passing with XBee radios has been used previously with DIY joysticks, but the Skrolli article shows how to make it work easily with existing Amiga 500 controllers, such as the tank mouse or TAC-2 joystick. 

### About the designs

The selected components used in the prototypes below are based on whatever suitable components the local electronics store has at stock and whatever default values the datasheets suggest. Therefore the designs could be improved. 

The PCB schematics and layouts are created with [Fritzing](http://fritzing.org/home/). Sorry no Eagle files. 

The XBee pinout is shown [here](http://www.electronicwings.com/public/images/user_images/images/Sensor%20%26%20Modules/XBee/XBee_PinOut.png) that is utilized throughout this document. 

## Sender for Atari-type controller

The files for this design can be found in this repository in the directory [https://github.com/t33bu/wireless-atari-joystick/tree/master/sender](https://github.com/t33bu/wireless-atari-joystick/tree/master/sender).

The sender is built around the XBee radio and male DB9 connector that connects the joystick into the board. The pin mapping is shown below. 

![Pin mapping](https://github.com/t33bu/wireless-atari-joystick/blob/master/sender/pin-mappings.png)

In the PCB, two 4-channel level converters are utilized to connect the six lines, e.g. [BOB-12009](https://www.sparkfun.com/products/12009). BOB-12009 is based on simple transistors and does not require additional control lines that, for example, some ICs in the 74-series suitable as level converters would require. 

DIY joysticks can use any voltage available, but retro joysticks utilize 5V voltage. XBee radio operates with 3.3V. Thus, the board uses 5V and 3.3V regulators assuming 9V battery as the power supply.

![Sender PCB](https://github.com/t33bu/wireless-atari-joystick/blob/master/sender/sender-pcb.png)

A sender device prototype is connected to retro Tac-2 joystick. 

![TAC-2 proto](https://github.com/t33bu/wireless-atari-joystick/blob/master/sender/sender-tac-2.png)

## Receiver for Amiga 500

The files for this design can be found in this repository in the directory [https://github.com/t33bu/wireless-atari-joystick/tree/master/receiver](https://github.com/t33bu/wireless-atari-joystick/tree/master/receiver).

The Amiga 500 ports CN1 and CN2 provide the power needed for the receiver. The ports output maximum 50mA which is quite enough for the XBee radio using ~30mA for receiving. A female DB9 connector connects the board to the port. The following pin mappings are used to connect the XBee output pins into the Amiga 500 controller ports (CN1 or CN2). Note that some Atari-type joysticks use slightly different pinout, e.g. pin 5 may be used for buttons.  

![Pin mappings](https://github.com/t33bu/wireless-atari-joystick/blob/master/receiver/pin-mappings.png)

The port CN voltage is 5V, therefore a 3.3V regulator is needed in the board for the radio and level converters.

![Receiver PCB](https://github.com/t33bu/wireless-atari-joystick/blob/master/receiver/receiver-pcb.png) 
(Image created with [Fritzing](http://fritzing.org/home/))

The receiver proto connected to Amiga 500. 

![Amiga receiver](https://github.com/t33bu/wireless-atari-joystick/blob/master/receiver/receiver_amiga.png)

## Analog DIY joystick

The files for this design can be found in this repository in the directory [https://github.com/t33bu/wireless-atari-joystick/tree/master/analog-diy](analog-diy).

The ATtiny841 microcontroller to extend the above idea for wireless analog DIY joysticks. Analog joysticks output the position of the stick with changing voltage along the x- and y-axes, from ground to VCC, which needs to be sampled to detect the stick position. In a way, the voltages give the coordinates of the stick position. The intergated AD converter simply translates the analog position changes into digital signals _up, down, left, right_. 

Now, along the x-axis the minimum voltage is at the maximum right position (ground, for example) and maximum voltage (VCC) at the maximum left position. With 8-bit AD-converter you see the voltages as values between 0...255. The idle position of the joystick is somewhere in the middle  of the scale, e.g. around 128. The same goes with the y-axis. (Analog joysticks often contain potentiometers that can be used to modify the position voltages.) 

Below is the schematics for a wireless analog joystick board that uses the ATtiny841 microcontroller to read the stick position and XBee radios to transmit the state changes. ATtiny841 was selected due to small size (as a SMD component) and having just enough I/O pins. 

![PCB](https://github.com/t33bu/wireless-atari-joystick/blob/master/analog-diy/analog-diy-pcb.png)
(Image created with [Fritzing](http://fritzing.org/home/))

ATTiny841 pinout can be seen [here](https://github.com/SpenceKonde/ATTinyCore/blob/master/avr/extras/Pinout_x41.jpg). To **connect the radio to the MCU**, following pins are connected. MCU pins PA5-PA2 provide the joystick position digital signal to the radio. The MCU ADC and radio require a reference voltage for sampling the inputs that is provided through pins AREF / VREF. Lastly, power and RESET pins are provided for the MCU and radio. MCU uses its internal clock (1MHz) for operation, thus no external clock is considered nor MCU fuses need to be modified.

To **connect an analog joystick**, such as common thumb joystick, to the board you need to connect 5 pins: VCC, ground, X-axis, Y-axis and button. The connector "joystick" connects the pins followingly: 
* Button (the rightmost pin) directly to the radio input pin (DIO5) that is designated as the button pin
* Next two pins from the right are the position pins that are connected to the MCU I/O pins (PA6 and PB2 aka channels ADC6 and ADC8)
* Rest two pins provide VCC and ground for the joystick. 

The connector below it is basically **power supply and programming interface** for the MCU (to give a possibility for future improvements). This connector reuses some of the radio and MCU I/O pins for programming through MOSI (PA6), MISO (PA5 / DIO1), SCK (PA4 / DIO2) and RESET pins. Also it provides serial output through pin TXD0 for debugging purposes.

The images below show a working prototype. (Yes, it's rather ugly but actually fits well in my  hand..) Thumb joystick is connected through an off-the-shelf breakout board. In this prototype, power is provided by a button cell (CR2032), shown on the left side of the box. The solution could be better as this battery has only a small capacity, around 200mAh, and the battery can't be changed without opening the box. 

![Analog DIY prototypes](https://github.com/t33bu/wireless-atari-joystick/blob/master/analog-diy/analog-diy-proto.png)