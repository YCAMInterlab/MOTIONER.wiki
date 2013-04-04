# MOTIONER  
## Low cost open source inertial motion capture system
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/MOTIONER.jpg)

MOTIONER is a low cost inertial motion capture system developed for the RAM project(Reactor for Awareness in Motion) at Yamaguchi Center for Arts in Media (YCAM). Using MOTIONER, you can capture, record and playback body movements, and send the data via OSC messages over a network. MOTIONER is designed to work with RAM Dance Toolkit using openFrameworks, and will work with creative coding environments that provide OSC. MOTIONER is developed in collaboration with Yoko Ando (The Forsythe Company) and other dancers. MOTIONER is a light weight, low-stress, and low latency system. Because it's an inertial system, the sensors can be attached either inside or on the outside of clothing.

## System
The system includes 18 inertial measurement units (IMUs), one controller, a set of attachment straps, and the MOTIONER application on Mac or Windows , allowing users to capture whole body movement.

### IMU
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/IMU.JPG)

### Controller
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/Controller.jpg)

### Straps
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/Strap.jpg)

### MOTIONER application
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/MOTIONERApp.png)

### System diagram
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/SytemChart.png)  
You can choose where to send OSC motion data by setting the IP address and port number in the MOTIONER application.

The IP address can be `localhost` or anywhere in the same network.

## Build / Use MOTIONER
* [Parts / Materials list](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list)
* [Make MOTIONER IMU and Controller](https://github.com/YCAMInterlab/MOTIONER/wiki/How-to-make)
* [Make case and strap](https://github.com/YCAMInterlab/MOTIONER/wiki/Make-case-and-strap)
* [Wear MOTIONER](https://github.com/YCAMInterLab/MOTIONER/wiki/wear-MOTIONER)
* [Use MOTIONER](https://github.com/YCAMInterlab/MOTIONER/wiki/How-to-use)

## Licenses

### Software
MOTIONER software by YCAM InterLab and Yoshito Onishi is licensed under the 
[Apache License, Version2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

    Copyright 2012-2013 YCAMInterLab and Yoshito Onishi

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

### Arduino, Processing sketch and mbed code
Copyright 2012-2013 YCAMInterLab and Yoshito Onishi

MOTIONER Arduino sketch and mbed code by YCAM InterLab and Yoshito Onishi are licensed under the 
[GNU GPL(General Public License) v3.0](http://www.gnu.org/licenses/gpl.html)

### Hardware
Copyright 2012-2013 YCAMInterLab and Yoshito Onishi

<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">MOTIONER pcb board, vacuum case and strap</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.<br />Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="http://github.com/YCAMInterlab/MOTIONER" rel="dct:source">http://github.com/YCAMInterlab/MOTIONER</a>.

## Download
### Application
For more details, please see [how to use](https://github.com/YCAMInterlab/MOTIONER/wiki/How-to-use)
* [MacOSX]() (10.6+)
* [Windows]() (Vista and 7)

### Hardware
For more details, please see [how to make](https://github.com/YCAMInterlab/MOTIONER/wiki/How-to-make)
* [XBee Wi-Fi settings]() (For the controller)
* [mbed binary]() (For the controller)
* [Arduino sketch]() (Tests, calibration and firmware for the IMUs)
* [Processing sketch]() (Calibration and visualization for the IMUs)
* [Schematics(pdf)]()
* [Eagle files]() (To make or order your own PCBs)