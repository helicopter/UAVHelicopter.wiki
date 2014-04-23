## X-Plane 10 
See http://www.nuclearprojects.com/xplane/xplaneref.html for structure format for sending data to xplane.
Each message to send to xplane consists of a header
and multiple data input structures. Each data input structure consists of
a four byte integer index value, which matches the index of the data
to be set in the data input & output screen in xplain, and an
array of 8 four byte floating point values (i.e. float[8]) for a total size of 4+8*4 per 'message' (not including header information).
Where a 'message' is a set of data values associated with an identifier defined in xplane.
E.g. Message ID 6 is associated with the Pitch Collective message.
The ID of the various messages can be found in xplane if you
click 'Settings->Data Input & output'. The values on the far left side represents
the message ID for that message. I.e. message id 39 is the Prop Pitch message.
See the SimulatorByteFormatIntegration.xlsx document for an example message that is can be received from xplane. 

## SPI
See page 195 of avr2560 datasheet.
From: http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus
The Serial Peripheral Interface bus or SPI bus is a synchronous serial data link de facto standard, named by Motorola, that operates in full duplex mode. Devices communicate in master/slave mode where the master device initiates the data frame. Multiple slave devices are allowed with individual slave select lines. Sometimes SPI is called a four-wire serial bus, contrasting with three-, two-, and one-wire serial buses. SPI is often referred to as SSI (Synchronous Serial Interface).

SCLK : Serial Clock (output from master).
MOSI : Master Output, Slave Input (output from master).
MISO : Master Input, Slave Output (output from slave).
SS : Slave Select (active low, output from master).

Communication is initiated between the master (CPU) and the sensor by first pulling low the Slave Select (SS) pin (write to 0 to the pin, e.g. 	PORTB &= ~(1<<DDB0))
If in master mode, the two devices uses the clock line (SCLK) to synchronize sending data between the two devices. 

Data is always shifted to the other device using the Master Out Slave In line. This is because if the CPU is communicating to the device, the CPU is the master, and if the device is initiating the communication, and sending data to the CPU, then it is the master. The data that is sent out on the Master Out Slave In line is received on the Master In Slave Out line.

## I2C / Two Wire (TW)
I²C (Inter-Integrated Circuit, referred to as I-squared-C, I-two-C, or IIC) is a multimaster serial single-ended computer bus invented by the Philips semiconductor division, today NXP Semiconductors, and used for attaching low-speed peripherals to a motherboard, embedded system, cellphone, or other digital electronic devices. (http://en.wikipedia.org/wiki/I%C2%B2C)

The two-wire interface consists of two signal lines named SDA (serial data) and SCL (serial clock) (plus a ground line, of course). All devices participating in the bus are connected together, using open-drain driver circuitry, so the wires must be terminated using appropriate pullup resistors. The pullups must be small enough to recharge the line capacity in short enough time compared to the desired maximal clock frequency, yet large enough so all drivers will not be overloaded. There are formulas in the datasheet that help selecting the pullups.
http://www.nongnu.org/avr-libc/user-manual/group__twi__demo.html
## NEMA 
NMEA 0183 is a combined electrical and data specification for communication between marine electronics such as echo sounder, sonars, anemometer, gyrocompass, autopilot, GPS receivers and many other types of instruments. It has been defined by, and is controlled by, the National Marine Electronics Association. 

## UBX
UBX is u-blox GPS's proprietary protocol for reading data from their GPS.