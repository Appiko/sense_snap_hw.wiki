## **Block Diagram**
![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/Sense_rev3_Block%20Diagram.jpg)
Fig. 1: *Sense_rev3 Block Diagram*

### Power Supply:
We are using two 1.2 Volts, that is 2.4 Volts supply, to power up the sense unit.
These batteries have a capacity of 2100mAh, and will last for many months based on the current consumption calculations.

The PIR sensor needs a supply of 2-15V to function properly, and the MDBT42Q module can be supplied with 2.6 - 3.6V.
We are using a MOSFET, "TSM2301" for reverse current protection.

### PIR Sensor
The PIR (Passive Infrared) sensor is used to sense motion.
They are small, inexpensive, low-power, easy to use and don't wear out. 
PIR basically consists of pyroelectric sensor which can detect change in levels of infrared radiation. 
Everything (warm blooded animals) has infrared (IR) energy. 
The IR radiation of an object depends on different parameters such as its temperature, color, and texture.
This radiation is not visible with the human eye, but PIR sensors can detect it.

When a body, with a temperature different to ambient, moves into the detection field of a
PIR sensor, the sensor provides a small signal. This signal is in the range of 1 mVpp.
This small voltage is around a DC offset signal that may significantly vary from one sensor to
another. For this reason, it is mandatory to cancel the DC part of the signal and to amplify
the AC part.

### RGB LED
The RGB LEDs come into the picture when the sensor module is being configured by the user.


### Amplifier with Band Pass Filter
To detect the PIR output a two stage architecture based on op-amp is used to condition the output of PIR sensor. 
This helps us get the output signal in our required frequency range, that is 2Hz to 10Hz, and also amplifies the output signal.


### BLE Module: MDBT42Q
The BLE Module is in sleep mode and gets activated only when there is an output from the PIR sensor. 
It sends the information to another BLE module/s on the Snap unit or other Sense units, based on the requirement senario.

### Audio Jack
The Audio Jack connects to DSLR cameras.
When there's a requirement or we are unable to use the wireless communication, we can trigger the camera using this.
