## The Circuit
![alt text](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PIR.PNG)
**_PIR Sensor_**

The PIR sensor works properly with a supply of 2.2 - 15V range. We had the following three PIR sensors in line which were all tested with sense_rev3: 
* [LHI968](http://www.excelitas.com/downloads/LHi%20968%20PYD%201398%20-%20High-End%20Pyro.pdf)
* [D204B](https://radiodetali.com/media/catalog/product/d/2/d204b.pdf)
* [KP506B](http://en.salens.cn/upfiles/file/pir/KP506B.pdf)

After doing some field testing with all three of them, we finalised to use "D204B", because of its better coverage and longer range.

So, our power source, two AA batteries is sufficient for operating it. If there's any motion detected by the PIR, in the detection zone (as per the Fresnel Lens configurations), it generates an output signal on the Vout pin.
We use a bias resistor, R11, required for the sensor.

The signal PIR_OUT goes through a two-stage architecture based on opamps for signal conditioning.
We are using [TLV8802](http://www.ti.com/lit/ds/symlink/tlv8802.pdf), which is an ultra-low-power operational amplifier IC with two op-amps inbuilt. 

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_OpAmp_Circuit.PNG)

**_Two-stage Architecture for detecting Motion_**

Both stages of op-amp are similar to each other. The signal undergoes amplification and filtering in both stages.
It cancels the DC part of the signal and filters the high-frequency noise that could lead to false detections.
In first case an active band-pass filter with a lower cut-off frequency of 0.219Hz (f<sub>low1</sub> = 1/(2 x π x R6 x C8) and high cut-off frequency of 15.611Hz (f<sub>high1</sub> = 1/(2 x π x R7 x C9) filters the signal.
And in the second stage, the high cut-off frequency is 15.611Hz (f<sub>high1</sub> = 1/(2 x π x R8 x C10) and the low cut-off frequency is variable depending on the resistance value which can be changed using the programmable rheostat ([MCP4012T-503E/CH](http://ww1.microchip.com/downloads/en/DeviceDoc/20001978D.pdf)).

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_Prog_Rheostat.PNG)

The stage gain is 46.45 (Gain<sub>1</sub> = 1 + R7/R6). This amplification allows a usable signal that is higher than the noise level. The second stage gain changes as per the resistor value set. If the rheostat is set to be at Zero Ohms, the 16.5kOhm resistance and the Wiper resistance in series will give a resistance of 17kOhm(approx.) which makes the second stage Gain to be xxx. And, when the rheostat value is set to at maximum, the gain decreases to yyy. So, the overall gain(Gain<sub>T</sub> = Gain<sub>1</sub>*Gain<sub>2</sub>) of the amplifier circuit varies from ggg to hhh.

For the second stage, we use a 1.2V signal achieved from the voltage divider (R3 & R4) across the 2.4V supply voltage, as a reference voltage for the op-amp. This will offset the signal by 1.2 Volts, allowing the new signal to swing in both positive and negative halves for up to 1.2V before saturating.

At the output of [TLV8802](http://www.ti.com/lit/ds/symlink/tlv8802.pdf), R9 provides capacitive isolation and combined with C12 form the output filter and ADC reservoir capacitor to drive the ADC. As per the recommended design guidelines in the datasheet, we must add series resistance to the output when driving capacitive loads, particularly cables and ADC inputs.

Finally, the properly conditioned AMP_SIGNAL is sent to the MDBT42Q module's analog pin as Vin+ for Differential ADC. For Vin- of the Differential ADC we give the DC offset of the output signal of the two-stage architecture, i.e., AMP_OFFSET as you can see in the schematics above. The difference between these two signals is passed through a gain stage (from 1/6 to 4, details in the [nRF52810 datasheet](http://infocenter.nordicsemi.com/pdf/nRF52810_PS_v1.1.pdf)) and then samples are collected from this signal by the 12-bit Analog-to-Digital Converter. This ADC uses Successive approximation analog-to-digital converter architecture (SAADC).


![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_nRF52810.PNG)


The [_**MDBT42Q BLE module**_](http://statics3.seeedstudio.com/assets/file/bazaar/product/MDBT42Q-Version_B.pdf) is based on Nordic Semiconductor's nRF52810 SoC, which has GPIO, I2C, SPI, UART, PWM and ADC interfaces for connecting sensors and peripherals. So, we are using the GPIOs and ADCs for communicating with the PIR sensor, Dual-LED, a momentary push button, and an audio jack.

The PIR sensor outputs are given to analog pins of the module for ADC sampling, which is done at a sampling rate of 20Hz. As the output of PIR sensors will be at very low frequencies (less than 10Hz), according to Nyquist's Theorem the sampling frequency should be more than or equal to the double of that frequency ( fs(20Hz) >= 2*fm ).

We are using the following pins of the MDBT42Q module:

| Pin No. | Name | _Description_ |
| -------- | -------- | --------- |
|11|VDD|Supply|
|8|VDD|VDD is supplied to an Analog pin to measure Battery Voltage|
|1,12,24,39|GND|Ground|
|2|Button|Momentary push button|
|3|LED_RED|Dual-LED red|
|4|LED_GREEN|Dual-LED green|
|5|LED_SENSE|Light sensor|
|9|DEC|1V3 regulator supply decoupling. Input from DC/DC converter. Output from 1V3 LDO.|
|10|DCC|DC/DC converter output pin.|
|13,14|XL1, XL2|Connection to 32.768khz crystal (LFXO)|
|17|AMP_OFFSET|DC part of output signal|
|18|AMP_SIGNAL|Output signal of PIR, after signal conditioning|
|27|TRIGGER| trigger camera via audio jack|
|26|FOCUS|focus camera via audio jack|
|25|AUDIO_JACK_IO||
|34|TX|Digital I/O configurable as Tx pin|
|31|RX|Digital I/O configurable as Rx pin|
|35|RESET|Digital I/O configurable as system RESET pin|
|37|SWDIO|Serial Wire debug I/O for debugging and programming|
|36|SWDCLK|Serial Wire debug clock input for debugging and programming|
|33|GPIO1|General purpose digital I/O 1|
|32|GPIO2|General purpose digital I/O 2|
|6,7,15,16,21,22,23,28,29,30,38,40,41|NC| - |

* The VDD pin is directly powered by the AA batteries.
* The [Dual-LED's](http://www.sunledusa.com/products/spec/XZMDKVG45S.pdf) Red and Green anodes are connected to GPIO pins 3 and 4 respectively.
* LED_SENSE is for using the LED as a photodiode to find if it's day or night outside. We can use an LED as a photodiode by measuring the voltage across it when it's exposed to external light.

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_LC_Filter.PNG)
* DEC and DCC pins are connected with an external LC filter for using the [Internal DC/DC regulator](http://infocenter.nordicsemi.com/topic/com.nordic.infocenter.nrf52832.ps.v1.1/power.html?cp=2_1_0_17_0#topic). Using the DC/DC regulator will reduce current consumption compared to when using the LDO regulator.
* XL1 and XL2 are connected to a low-frequency [crystal ](http://mercuryunited.com/pdf/t38G26G15G_32768.pdf) of 32.768 kHz frequency. Capacitors used are of "8pF", whose calculations are better explained [here](https://devzone.nordicsemi.com/question/24030/capacitors-for-16mhz-xtal/).

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_AudioJack.PNG)
* TRIGGER, FOCUS and AUDIO_JACK_IO pins are for the [audio jack](http://www.mouser.com/ds/2/18/55010544001110_acjx-mv35-x-771215.pdf). FOCUS is for autofocusing on whichever animal/object is detected by the sensor and TRIGGER takes a snap or record a video. This is done by pulling these pins LOW, as they are active-high. AUDIO_JACK_IO is for any future use.

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PogoProg.PNG)
* **TX, RX, RESET, SWDIO, SWDCLK, GPIO1, and GPIO2** are designed to be used for debugging or programming the nRF controller. We will be using a Pogo-programmer for connecting to these pins.
TX and RX are for communicating the controller with the computer.