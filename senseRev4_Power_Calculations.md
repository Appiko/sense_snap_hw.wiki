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