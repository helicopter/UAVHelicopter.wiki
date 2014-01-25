- Pull up and pull down resistors are used to avoid unknown states on the pins. There are actually 3 states on a pin. High, low, and disconnected. In the disconnected state, if the pin wasn't set to be pulled high, or pulled low, then then a physical thing is disconnected from the pin, then the pin might oscillate back and forth between high and low for awhile due to stray current on the wire. (An example of high, low, and disconnected is that of a light switch. If the light is on, the state is high, if the light is off, the state is low, and if the light is totally unplugged, then it's disconnected)
- A port consists of a Data Register (PORTx), Data Direction Register (DDRx) and Port Input Pins (PINx). The Port Input Pins I/O location is read only, while the Data Register and Data Direction Register are read/write. However, writing a logical one to a bit in the PINx register will result in a toggle in the corresponding bit in the Data Register.(page 70 of atmelavr2560 data sheet) 
- The DDxn bit in the DDRx Register selects the direction of this pin. If DDxn is written logic one,
Pxn is configured as an output pin. If DDxn is written logic zero, Pxn is configured as an input
pin.
If PORTxn is written logic one when the pin is configured as an input pin, the pull-up resistor is
activated. To switch the pull-up resistor off, PORTxn has to be written logic zero or the pin has to
be configured as an output pin. The port pins are tri-stated when reset condition becomes active,
even if no clocks are running.
If PORTxn is written logic one when the pin is configured as an output pin, the port pin is driven
high (one). If PORTxn is written logic zero when the pin is configured as an output pin, the port
pin is driven low (zero).
- After setting a value on a pin, before it's immediately read, you'll want to delay for a cycle. This is to avoid metastability.
- metastability is a brief state in which the voltage hasn't settled on a high or a low point yet.
http://en.wikipedia.org/wiki/Metastability_in_electronics
- To write values to a pin, use the PORTx memory location. PORTx is read/write but PINx is read only, even though you can technically write to it. PINx is used for input pins, whereas PORTx is for output. (start of chapter 13 in the AVR2560 datasheet)
