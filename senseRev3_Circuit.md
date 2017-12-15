## The Circuit
![alt text](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/PIR.JPG)
**_PIR Sensor_**

The PIR sensor([LHI968](https://www.google.co.in/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&ved=0ahUKEwjz7pqkn4nYAhUK148KHeqvBHMQFggyMAE&url=http%3A%2F%2Fwww.excelitas.com%2Fdownloads%2FLHi%2520968%2520PYD%25201398%2520-%2520High-End%2520Pyro.pdf&usg=AOvVaw0XOno4wlyZJOjFjk4zkmQB)) work properly with a supply of 2.2 - 15V range. So, our power source, two AA batteries is sufficient for operating it. If there's any motion detected by the PIR, in the detection zone (as per the Fresnel Lens configurations), it generates an output signal on the Vout pin. We use a bias resistor, R8, for controlling the amount of current we are allowing to the op-amp.

The signal PIR_OUT goes through a two-stage architecture based on opamps for signal conditioning. We are using TLV8802, which is an ultra-low-power operational amplifier IC with two op-amps inbuilt. 

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/OP_AMP.JPG)

**_Two-stage Architecture for detecting Motion_**

The first stage amplifies the signal. It cancels the DC part of the signal and filters the high-frequency noise that could lead to false detections. 
R3 and C2 perform as a low pass filter with cut-off frequency of 15.063Hz (fhigh1 = 1/(2 x π x R3 x C2)).
The second filter is used to reject the DC part of the signal. R4 and C4 perform a high pass filter that has a cut-off frequency of 0.338 Hz (flow1 = 1/(2 x π x R4 x C4)). 
The stage gain is 31.91 (Gain1 = 1 + R3/R4). This amplification allows a usable signal that is higher than the noise level.

Now, the output signal, OUT_A is send to the second stage of the op-amp architecture. It undergoes filtering and amplification in this stage.

As for filtering, the low and high cut-off frequencies respectively are 0.338 Hz (flow2 = 1/(2 x π x R5 x C3)) and 15.063 Hz (fhigh2 = 1/(2 x π x R7 x C5)). The gain of this stage is -31.91 (Gain2 = -R7/R5).
In this stage, we use a 1.2V signal achieved from the voltage divider (R1 & R2) across the 2.4V supply voltage, as a reference voltage for the op-amp.
At the output of TLV8802 R6 provides capacitive isolation and combined with C6 form the output filter and ADC reservoir capacitor to drive the ADC. As per the recommended design guidlines in the datasheet we must add series resistance to the output when driving capacitive loads, particularly cables and ADC inputs. Finally the properly conditioned AMP_Signal is send to the MDBT42Q module's analog pin.

The MDBT42Q BLE module based on Nordic Semiconductor's nRF52832 SoC, which has GPIO, I2C, SPI, UART, I2S, PWM and ADC interfaces for connecting sensors and peripherals. So, we are using the GPIO, ADC, I2C and SPI interfaces for communicating with the PIR sensor, RGB LED, a momentary push button and an audio jack.

The PIR sensor outputs are given to analog pins of the module for ADC sampling, which is done at a sampling rate of 20 Hz. 
