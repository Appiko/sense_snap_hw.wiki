# SenseRev4_Testing

We did the testing is three phases:
1. Circuit Simulation (on Tina-TI software)
2. Practical Testing

## Circuit Simulation
To get a quick idea of whether the circuit will work properly, we ran a simulation test of the Op-Amp circuit on Tina-TI software tool provided by Texas Instruments. 
Giving an input of 2mV, with an offset of 800mV we got an output of 1.83V on the second stage of amplification, i.e., the gain is = (1.83/0.002) = **915**. But the theoretical calculation says it should be 1018.25.

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/Testing_Simulation_2mVinput_02.JPG)


![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/Testing_Simulation_2mVinput.JPG)

OP-Amp testing by giving a 2mV input to the circuit board using Waveform generator and taking the readings through the Oscilloscope, we got the following results:

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/Testing_2mVinput.JPG)

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev3/Images/Testing_2mVinput_2.JPG)

## Practical Testing
In the practical testing, we set up the enclosure as described in the [Sensor-Setup](https://github.com/Appiko/sense_snap_hw/wiki/senseRev3_Sensor-Setup) section and recorded different reading values at different distances from the sensor unit. The reading can be found it the following [Google sheets](https://docs.google.com/spreadsheets/d/19pu0TZ-ztsiIU5sknP0k_q4x_SnI5s5w0104INLhtx4/edit#gid=0).