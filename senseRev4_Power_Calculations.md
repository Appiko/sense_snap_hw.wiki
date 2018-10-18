# Introduction 

This page will give information about average current consumption of senseRev4 in different operating states. This
data is used to calculate the battery life of senseRev4 for 2 AA Ni-MH Batteries. We cannot directly measure average current with Multi-meter over a longer period of time. So for that we use uCurrent. uCurrent is a device which gives voltage proportional to input current without affecting input current. 

# Block diagram
![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PWR_Calc_Setup_Block_Diagram.png)

As shown in block diagram, uCurrent is connected in series between battery and senseRev4 board. At output side we will get voltage proportional to input current. This proportionality constant can be changed according to requirements. There are 3 different voltage current ratios available for uCurrent : 

1. 1mv/nA
1. 1mV/uA
1. 100mV/mA

We have used 2nd and 3rd ratios for different calculations.

The average value for current consumption is calculated over 5 sec for different states of sensepiRev4.

### Average current consumption in different states:

| State  | Average Current Consumption | Unit |
| :----: |  -------------: | :----- |
|Advertisement | 20.8301 | mA |
|Connected | 73.5403 | mA |
|Sensing with LED feedback | 98.6062 | uA |
|Sensing without LED feedback | 20.4648 | uA |


### Snap shots of tests conducted:

These are the snapshots of voltage waveform at output port of uCurrent in different states. For this 'Analog Discovery 2' is used as oscilloscope. Here we can observe voltages proportional to current consumed by senseRev4.

Formula to convert voltage reading in current :

I = (conversion factor) * voltage (unit)

#### 1. Advertisement: 

For this uCurrent was set in a mode where it was giving 100mV for every 1mA. So conversion factor will be '0.1' and unit will be 'mA'.

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PWR_Calc_Adv_avg_uA.png)

#### 2. Connected:

For this uCurrent was set in mode where it was giving 100mV for every 1mA. So conversion factor will be '0.1' and unit will be 'mA'

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PWR_Calc_Conn_avg_uA.png)

#### 3. Sensing with LED feedback:

For this uCurrent was set in mode where it was giving 1mV for every 1uA. So conversion factor will be '1' and unit will be 'uA'

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PWR_Calc_Sense_w_led_avg_uA.png)

#### 4. Sensing without LED feedback:
For this uCurrent was set in mode where it was giving 1mV for every 1uA. So conversion factor will be '1' and unit will be 'uA'

![](https://github.com/Appiko/sense_snap_hw/blob/master/sense_rev4/Images/SenseRev4_PWR_Calc_Sense_wo_led_avg_uA.png)

