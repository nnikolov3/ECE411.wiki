## Design Review Notes

**Our Team Number: 1**

**Reviewing Team Number: 13**

###  Bypass capacitors for some of the unused pins on the ATMEGA 328p?
We built the ATMega on a breadboard and tested it using air wires.  We did not run into any issues at that point. We also followed the standard 328p layout, which did not include the bypass capacitors. 

###  Does SCL/SDA need a pull up resistor?
Based on our test with a breadboard and by looking at the I2C layout on the standard arduino, we figured that the pull up resistor for I2C is internal to the ATMega and are unnecessary for our circuit.

###  Why is there a DRC error on charge board layout?
We are using a charge daughter board for our battery, we are connecting the charge board through pins on our main PCB.  This results in “courtyard” overlaps. After testing the pins on the layout, the “courtyard” overlaps do not result in any real problem. 

###  What’s the battery OUT value?
There was apparently some confusion about our BatteryOUT value on the schematics.  It’s meant to be a voltage value, it is not entirely clear. We solved this by adding descriptive text on the PCB.

###  Do we have a spot for programming?
We are planning on programming our board using a second arduino.  That means our programming output is different from many other groups. 

###  Is the trace large enough for our current?
We are planning on running multiple LEDs on our PCB.  That means that it’s possible we might have a lot of current draw from those LEDs. We used three different PCB trace width calculators to avoid damaging our traces. 

###  Some of our pinouts to daughter boards weren’t entirely clear.
This needed to be more clear in the schematic. To solve this we added descriptive text on the schematic. 
