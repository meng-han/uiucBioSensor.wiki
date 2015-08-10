Welcome to the uiucBioSensor wiki!

This is a Windows GUI application for Bio-electro chemical sensor project at University of Illinois at Urbana - Champaign.

This tool is built with Qt 5.3 and Qt creator 3.1.2. This is built for 64-bit Windows 7, 8, and 8.1. 

# Communication Protocol
This front-end GUI will communicate with Arduino board. 

GUI -> Arduino board: GUI will prepare a string that is sent to Arduino board. The string format is:
EXP_TYPE, setting1, setting2, setting3, setting4, EXP_TYPE, setting1, setting2, setting3, setting4,...

EXP_TYPE: 1 - Set Potential, 2 - LSV, 3 - OCV, 4 - LSCV

Settings:
1 - Set Potential: there are three possible settings: Anode Potential (Voltage, double), Experiment Duration (Min, int), Time Interval for reading data (Seconds, int)
2 - LSV: Scan Rate (mV/s, int), Maximum Anode (upper bound, Voltage, double), Minimum Anode (lower bound, Voltage, double)
3 - OCV: Experiment Duration (Min, int), Time Interval for reading data (Seconds, int)
4 - LSCV: Scan Rate (mV/s, int), Maximum Anode (upper bound, Voltage, double), Number of Cycles (int), Minimum Anode (lower bound, Voltage, double)

A sample string that is sent to Arduino is:
1,-0.5,120,60,,3,120,60,,

1 (experiment type 1, which is set potential on electrode 1), -0.5 (anode potential in voltage), 120 (min for experiment duration), 60 (seconds as frequency for reading data), (This is void because there are only three settings for Set Potential), 3 (experiment type 3, which is OCV on electrode 2), 120 (experiment duration in minutes), 60 (data reading frequency in seconds), (Void because there are only two settings for OCV), (void, same reason)

# Working Progress Demo
[https://www.youtube.com/watch?v=f8pcowPhm8w](https://www.youtube.com/watch?v=f8pcowPhm8w)

# Group Members
1. Professor [Roland Cusick](http://cee.illinois.edu/faculty/rolandcusick)
2. Professor [Joshua Peschel](http://cee.illinois.edu/faculty/joshuapeschel)
3. Christine McCarthy
4. Adam Burns
5. Meng Han