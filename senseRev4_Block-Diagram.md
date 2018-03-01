## **Block Diagram**
![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_Block%20Diagram.png)
                                             *Sense_rev4 Block Diagram*

As you can see in the figure above, the sense_rev4 is a PIR based motion sensor. When it detects any motion the PIR sensor outputs a signal which undergoes signal conditioning and then to nRF52810 SoC based [MDBT42Q BLE Module](http://www.raytac.com/download/MDBT42/MDBT42Q-Version%20E.PDF) for ADC sampling. The MDBT42Q module then communicates to Snap unit(s) wirelessly or to the DSLR camera through a wire/cable via the audio jack. The objective here is to detect the motion of any wild animal with the PIR sensor and then communicate this information to the camera to take pictures or shoot a video.

### Power Supply:
We are using two AA batteries to power up the Sense unit. These batteries can be rechargeable or non-rechargeable AA batteries. The rechargeable AA batteries are usually of 1.3 Volts rating, whereas the non-rechargeable ones are of 1.5 Volts rating. These batteries can last for many months based on our current consumption calculations.

The PIR sensor needs a supply of 2.2 - 15V to function properly, and the MDBT42Q module can be supplied with 1.7 - 3.6V.
We are using a MOSFET, "[TSM2301](http://www.farnell.com/datasheets/74207.pdf)" for reverse current protection.

### PIR Sensor
The PIR (Passive Infrared) sensor is used to sense motion.
They are small, inexpensive, low-power, easy to use and don't wear out. 
PIR basically consists of a pyroelectric sensor which can detect a change in levels of infrared radiation. 
All warm-blooded animals have infrared (IR) radiation. 
The IR radiation of an object depends on different parameters such as its temperature, color, and texture.
This radiation is not visible to the human eye, but PIR sensors can detect it.

When a warm body, with a temperature other than the ambient temperature, moves into the field of detection of the PIR sensor, the sensor provides an output signal. This signal is in the range of 1 mVpp.
This small voltage is around a DC offset signal that may significantly vary from one sensor to
another. For this reason, it is mandatory to cancel the DC part of the signal and to amplify
the AC part.

### Dual-LED
The Dual-LED(Green and Red) come into picture when the sensor module is being configured by the user. They provide feedback when changing sensor settings.


### Amplifier with Band Pass Filter
To detect the PIR output a two-stage architecture based on op-amp is used to condition the output signal of PIR sensor. 
This helps us get the output signal in a required frequency range and also amplifies the output signal.


### BLE Module: MDBT42Q
The MDBT42Q Module is always in sleep mode and gets activated only when there is an output from the PIR sensor. 
It sends the information to another BLE module/s on the Snap unit or other Sense units, based on the requirement scenario.

### Audio Jack
The Audio Jack is to connect to DSLR cameras through a wire/cable.
When there is a requirement or we are unable to use the wireless communication, we can trigger the camera using this.
