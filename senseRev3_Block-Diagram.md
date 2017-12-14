## **Block Diagram**
![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/Sense_rev3_Block%20Diagram.jpg)
Fig. 1: *Sense_rev3 Block Diagram*

As you can see in figure 1 above, the sense_rev3 is a PIR sensor whose output goes through a signal conditioning and then to nRF52832 SoC based [MDBT42Q BLE Module](http://www.raytac.com/download/MDBT42/MDBT42Q-Version%20E.PDF). The BLE module then communicates to Smartphones or other devices over Bluetooth. It can also communicate directly to DSLR camera via the Audio jack. The objective here is to detect the motion of any wild animal with the PIR sensor and then communicate this information to the camera to take pictures or shoot a video.

### Power Supply:
We are using two 1.2 Volts, that is 2.4 Volts supply, to power up the sense unit.
These batteries have a capacity of 2100mAh, and will last for many months based on the current consumption calculations.

The PIR sensor needs a supply of 2.2-15V to function properly, and the MDBT42Q module can be supplied with 1.7 - 3.6V.
We are using a MOSFET, "TSM2301" for reverse current protection.

### PIR Sensor
The PIR (Passive Infrared) sensor is used to sense motion.
They are small, inexpensive, low-power, easy to use and don't wear out. 
PIR basically consists of a pyroelectric sensor which can detect a change in levels of infrared radiation. 
All warm-blooded animals have infrared (IR) radiation. 
The IR radiation of an object depends on different parameters such as its temperature, color and texture.
This radiation is not visible to the human eye, but PIR sensors can detect it.

When a body, with a temperature different to ambient, moves into the detection field of a
PIR sensor, the sensor provides a small signal. This signal is in the range of 1 mVpp.
This small voltage is around a DC offset signal that may significantly vary from one sensor to
another. For this reason, it is mandatory to cancel the DC part of the signal and to amplify
the AC part.

### RGB LED
The RGB LEDs come into the picture when the sensor module is being configured by the user.


### Amplifier with Band Pass Filter
To detect the PIR output a two-stage architecture based on op-amp is used to condition the output of PIR sensor. 
This helps us get the output signal in our required frequency range, that is 2Hz to 10Hz, and also amplifies the output signal.


### BLE Module: MDBT42Q
The BLE Module is in sleep mode and gets activated only when there is an output from the PIR sensor. 
It sends the information to another BLE module/s on the Snap unit or other Sense units, based on the requirement scenario.

### Audio Jack
The Audio Jack connects to DSLR cameras.
When there's a requirement or we are unable to use the wireless communication, we can trigger the camera using this.
