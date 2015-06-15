|[Overview](./Overview)|[System](System)|[Make circuit](./Make-MOTIONER-IMU-and-Controller)|[Make case+strap](./Make-case-and-strap)|[Wear](./wear-MOTIONER)|[Use](./Use-MOTIONER)|[Buying list](./Parts-list)|[Downloads](./Downloads)|
|---------|---------|---------|---------|---------|---------|---------|---------|

[TroubleShooting](./Troubleshooting)|[RAM project](http://interlab.ycam.jp/en/projects/ram)|
|---------|---------|

#Making the IMU and Controller


<h3 id="wiki-index">Table of Contents</h3>

* [Order](#Order)
* [Solder Stencil Mask](#Solder-Stencil-mask)
* [Build](#Build)
* [Upload Arduino Sketch](#Upload-Arduino-sketch)
* [Calibrate](#Calibrate)
* [Upload mbed Program](#Upload-mbed-program)
* [Setup XBee Wi-Fi](#Setup-XBee-Wi-Fi)
* [Prepare Cables](#Prepare-cables)

<!-- * [Connect all devices](#Connect-all-devices) -->

<h2 id="wiki-Order">Order</h2>

1. See the [Parts List](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list) for all the parts needed to make the MOTIONER system

    * If you can, we advise buying extra parts for the IMUs because fabrication with the reflow hotplate is a little difficult at first.

2. Download the following Eagle files and order PCBs from your favorite PCB service.

* In the following example we will walk through ordering PCBs from [FusionPCB](http://www.seeedstudio.com/depot/fusion-pcb-service-p-835.html)

    1. Download [Eagle Design Rule](http://www.seeedstudio.com/depot/datasheet/Fusion-eagle.zip) from [seeedstudio.com](http://www.seeedstudio.com/)

    2. Open `MOTIONERIMU.brd` with Eagle.
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle4.png)

    3. Select "File > CAM Processor" then select "File > Open > Job..." and open `Fusion Eagle/Seeed_Gerber_Generater_v0r95_DrillAlign.cam`
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle1.png)
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle2.png)

    4. Press the "Process Job" button.
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle3.png)

    5. FusionPCB needs the following files, so put them into one folder and archive them into a .zip file: `*.GTL` `*.GBL` `*.GTS` `*.GBS` `*.GTO` `*.GBO` `*.TXT`

    6. Go to the [FusionPCB site](http://www.seeedstudio.com/depot/fusion-pcb-service-p-835.html) and click "Choose File". Then attach the zip file from the previous step.

    7. Set PCB Thickness to 0.8 mm, the PCB Dimension is 5x5 cm, and Quantity to at least 20.
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/fusion0.png)
    8. Click "Add to Cart".

        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/fusion2.png)
    9. Next, create Gerber files for `MOTIONERController.brd`
    10. PCB Thickness should be 1.0~1.2 mm, the PCB Dimension is 10x10c m, and the Quantity is 10 (even though we only need one).
    11. Click "Add to Cart" to place the order.
    12. It normally takes about 2 weeks for the PCBs to arrive.

* You can also use [P板.com](http://www.p-ban.com/)
    * Ordering foundational material
        1. Go to [P板.com](http://www.p-ban.com/) and click on the 1-Click button.
        2. As shown in the following image, fill the text fields accordingly
		 ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pban0.png) 
        3. Proceed to check out 
        4. When checking out, when you are asked about the production file registration, please upload the `MOTIONERIM U_pban.zip`
    * Ordering implementation material
        1. Go to [P板.com](http://www.p-ban.com/) and click on the 1-Click button.
        2. As shown in the following image, fill the text fields accordingly
		![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pban1.png)         
        3. Proceed to check out 
        4. When checking out, when you are asked about the implementation file, use MOTIONERIMU_pban_Implementation / partslist.xls for the "parts list". Use the MOTIONERIMU_pban_Implementation / MOTIONER + IMU_face layout.pdf for "Implementation Figure". Finally, please upload the MOTIONERIMU_pban_Implementation / fabricationData.zip in the Gerber data for the metal mask.

[Back to top](#index)

<h2 id="wiki-Solder-Stencil-mask">Solder Stencil mask</h2>

* Make the stencil mask for solder paste.

1. Open `circuit/eagle/v051/imu/MOTIONERIMU.brd`
    
    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle4.png)
2. Press the "ULP" button in Eagle.
    
    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle5.png)
3. Open `circuit/stencil/cream-dxf.ulp`
    
4. Press the "Run" button. This creates a `.dxf` file in the `circuit/eagle/v051/imu/` directory.
    
    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle0.png)
5. We will only use the file `MOTIONERNode-tcream.dxf`. Open it with Adobe Illustrator or another application to print on a [cutting machine](http://silhouettejapan.jp/).
    
6. Cut the paper with the cutting machine.
<!-- write detail -->
    
<h2 id="wiki-Build">Build</h2>
    
1. Paint solder paste on the PCB boards.
  1. Place the four PCB boards with the the same thickness for IMU around the PCB and fix it in place tightly.
  2. Tape the surrounding boards in place.
  3. Make sure all the silver paint can be seen through the holes in the stencil.
  4. Keep a squeegee nearby and apply solder slowly, applying as much as possible with each pass.
  5. Remove unused solder paste with the squeegee, oriented vertically.
      * Don't apply too much pressure with the squeegee because it can remove almost all the solder paste and soldering will fail.
2. Place all the parts precisely on their pins.
    * Place all capacitors, resistors, LEDs, resonators, crystals and ICs on the PCB while referring Eagle PCB file.
    * It's good to place smaller parts first. For example, 0.1uF capacitors.
    * Don't forget that LEDs and ICs have polarity and a specific direction that they must face.
    * After putting parts on the pattern, press them softly to fix them in place.
    * If chips or ICs have moved out of place, pick them up and put them back again.
    * When you put ICs on the PCB, make sure to adjust the position to line up with the pins. Specifically, MPU6050 and HMC5883L should placed in the center of the pattern.
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/separate0.jpg)
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/put0.jpg)
    
3. Reflow PCBs using the hot plate.
    1. Put your MOTIONERIMU PCB on the hot plate.
     
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/heat2.jpg)

    2. Pre-heat the PCB at 180C for 3 minutes.
    3. Turn up the temperature to 230C.
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/heat0.jpg)

    4. Watch the solder paste.
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/heat1.jpg)
        
    5. After a few seconds, the solder paste will begin melting.
    6. When all solder paste has melted, wait 30 more seconds and then turn the hot plate off.
    7. Either wait until the hot plate cools down to remove it, or wait at least 30 seconds while being very careful not to burn yourself or anything else.
4. Check to make sure there are no solder bridges connecting pins that shouldn't be connected.
    * Using a tester is the easiest way to find bridges.
     
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/check0.jpg)
    * If you find a bridge, remove it with the desoldering braid.

        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/check1.jpg)
5. Solder pin sockets
    * 1x6pins
    * 2x3pins
    * 1x2pins
    * 
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/solder0.jpg)


[Back to top](#index)

<h2 id="wiki-Upload-Arduino-sketch">Upload Arduino sketch</h2>

### Prepare

1. Download and install [Arduino software](http://arduino.cc/en/Main/Software). See [Getting Started with  Arduino](http://arduino.cc/en/Guide/HomePage) for more details.
2. Warning: You will need to install the FTDI driver software if you are using a PC environment. If you PC is unable to recognize the port when you connect your Arduino to your PC via a USB cable, please download and install the driver from the [FTDI website](http://www.ftdichip.com/FTDrivers.htm).  
3. Download [MOTIONER Arduino sketch](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads/MOTIONER_Arduino_sketches.zip).
4. Copy folders inside of MOTIONER/Arduino/Libraries/ to under the your_Arduino_sketch_folder/Libraries/ folder.

### Burn bootloader to ATMega328P AU

1. Making an "Arduino ISP"
    1. If you are using the Arduino Duemilanove, please follow the steps below.
        1. Plug jumper wires into Arduino Duemilanove as shown in the follwing image.
        2. Plug a 120Ω resistor into Arduino Duemilanove as shown in follwing image.
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/isp0.png)
        3. Connect your Arduino Duemilanove to your Mac/PC.
        4. Choose Tools > Board > "Arduino Duemilanove w/ ATMega328".
        5. Select the correct serial port from Tools > Board. 
        6. Open File > Examples > Arduino ISP.
        7. Upload Arduino ISP from File > Upload.
    2. If you are using the Arduino Uno, please follow the steps below.
        1. Plug jumper wires into Arduino Uno as shown in the follwing image.
        2. Plug a 10μF capacitor into the Arduino Uno as shown in the following image.
            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/isp1.png)
	    ※ It is a good idea to use a prototyping shield if possible
        3. Connect your Arduino ISP to your Mac/PC.
        4. Choose Tools > Board > "Arduino Uno".
        5. Select the correct serial port from Tools > Board.
        6. Open File > Examples > Arduino ISP.
        7. Upload Arduino ISP from File > Upload.

2. Burn bootloader.
    1. Connect MOTIONERIMU 2x3pins socket to your Arduino ISP.
        * Brown cable in the above image is top left side on MOTIONERIMU.
    2. Choose Tools > Board > "Arduino Pro or Pro Mini (5V, 16MHz) w/ ATMega328".
    3. Select your Arduino ISP serial port.
    4. Select Tools > Programmer > "Arduino as ISP".
    5. Select Tools > "Burn Bootloader".
        * This may take a few minutes.

### First test (MOTIONERIMU as Arduino compatible)

1. Open Arduino/LEDandSerialDebug/LEDandSerialDebug.ino with Arduino.
2. Choose "Arduino Pro or Pro Mini (5V, 16MHz) w/ ATMega328" from Tools > Board.
3. Plug your MOTIONERIMU into your Mac/PC with a USB mini B cable, [FTDI Basic Breakout 5V](https://www.sparkfun.com/products/9716) and jumper wires. One LED on your MOTIONERIMU should turn on.
4. Select the correct serial port from Tools > Serial Port.
5. Upload the sketch on your MOTIONERIMU from File > Upload.
6. When finished uploading, the second LED on your MOTIONERIMU should start blinking.
7. Try to open Arduino Serial Monitor and set baudrate as 57600. You should see text that reads "-- MOTIONERIMU LED and serial debug --".
8. Congratulations! Now your MOTIONERIMU is working as a Arduino compatible board. If you couldn't upload the sketch or the LED wasn't blinking, make sure there are no solder bridges on the IMU board and that the directions for ICs are correct.
	
### Second test (Controller Area Network)

1. Upload Arduino/CANDebug/CANDebug.ino on your MOTIONERIMU.
2. Open Serial Monitor in Arduino software.
3. If you can see text like "0x55 0xAA 0x00 0xFF...", Controller Area Network(CAN) is working fine. If you see some text like "0x00 0x00..", the Controller Area Network(CAN) isn't working properly. In this situation, please try creating the Arduino ISP again. Also, double check your electronic connections in case there is a solder bridge or short circuit with the IC.

### Third test (IMU)

1. Upload Arduino/IMUDebug/IMUDebug.ino on your MOTIONERIMU.
2. Open Serial Monitor in Arduino software.
3. If you can see "calibration loaded from default values" at the bottom, your MOTIONERIMU is correctly working as an IMU. 

<h2 id="wiki-Calibrate">Calibrate</h2>

1. Create the base for the calibration
    1. First create the base
        1. Prepare the [360 degree rotation stepper motor](http://akizukidenshi.com/catalog/g/gM-01969/), [Grip](http://www.askul.co.jp/p/8484484/), and MDF(3mm thick)
        2. Make a hole in the MDF as shown below
		![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate0.png)
        3. Stick the MDF and the clip together
		![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate1.png)
        4. Secure the MOTIONER IMU to the base
    2. Next prepare the Arduino
        1. Prepare the Arduino Uno, [Button Switch](http://akizukidenshi.com/catalog/g/gP-02561/), Jumper Wire, [12kΩ Resistor](http://akizukidenshi.com/catalog/g/gR-25123/) and [Breadboard](http://akizukidenshi.com/catalog/g/gP-05294/)
        2. Connect the servo motor and Arduino Uno to the breadboard as shown below
               ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate2.png)
        
        4. Download [MOTIONER_calibration_sketches.](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_Arduino_sketches.zip)
        3. Open the MOTIONER_calibration_sketches/calibrationServo folder and open calibrationServo.ino
        5. Connect the Arduino Uno to the computer.
        6. Choose Tools > Board > "Arduino Uno".
        7. Select the correct serial port from Tools > Board.
        8. Select File > Upload to upload the sketch
        
        ※ If you decide to not create the base, you can perform the calibration by rotating the MOTIONER by hand

2. Do the calibration
    1. Connect your MOTIONERIMU to your Mac/PC.
    2. Make sure to upload Arduino/IMUDebug/IMUDebug.ino sketch on your MOTIONERIMU.
    3. Open Processing/MagnCalibration/MagnCalibration.pde
        0. Set `SERIAL_PORT_NUM` in the sketch to the correct one.
        1. Run the sketch.
        2. If you are using the pedestal for calibration, you can secure the MOTIONER IMU like in the following image. You can rotate the MOTIONER IMU by pressing the switch to move it 1 and 1/2 revolutions.  
	3. When you have finished rotating, switch the position of the MOTIONER IMU and clips and repeat for 3 different locations.
	![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate3.png)
	4. Rotate IMU 
	5. Our goal is to make the biggest sphere. This sketch is based on [RazorAHRS Extended magnetometer calibration](https://dev.qu.tu-berlin.de/projects/sf-razor-9dof-ahrs/wiki/Tutorial). See link also.
        6. If you got enough points, press ENTER/RETURN then calibrated data will be written to the MOTIONERIMU's internal EEPROM.
        7. You can reset calibration by pressing the 'r' key anytime.
    4. Open Processing/AcceCalibration/AcceCalibration.pde
        0. Set `SERIAL_PORT_NUM` in the sketch to correct one.
        1. Run the sketch.
        2. Rotate IMU gently in each direction because we need to measure pure gravity for the accelerometer. Our goal is get minimum and maximum gravity for each axis. X axis is the direction for the 6 pin connectors. Y axis is the direction for the 4 pin connectors and Z axis. If you think you moved the IMU too hard, press 'r' key to clear the current data. Also refer the following screen shots for an indication of what good and bad data looks like.
        3. When you're done, Press ENTER/RETURN. The calibrated data will be written to the MOTIONERIMU's internal EEPROM.
        4. You can reset calibration by pressing the 'r' key at anytime.
    5. Open Processing/GyroCalibration/GyroCalibration.pde
        0. Set `SERIAL_PORT_NUM` in the sketch to the correct one.
        1. Run sketch.
        2. Lay the IMU on your desk and let it come to an absolute rest.
        3. Press the 'r' key to get stable data.
        4. Wait about 10 seconds.
        5. When you're done, Press ENTER/RETURN. The calibrated data will be written to the MOTIONERIMU's internal EEPROM.
    6. Open Processing/GyroCalibration/IMUVisualization.pde
        0. Set the value for SERIAL_PORT_NUM to the correct port number 
        1. If you see the red square move on the screen, that means the calibration is successful! This corresponds to the movement of the MONITOR IMU.
        2. If the red square doesn't appear or move, please try the calibration steps again.

[Back to top](#index)


### Upload MOTIONERIMU firmware

1. Open up the Arduino IDE and choose Tools > Board > "Arduino Pro or Pro Mini (5V, 16MHz) w/ ATMega328" from the top menu.
2. Choose the correct serial port from Tools > Serial Port
3. Open Arduino/MOTIONERIMU/MOTIONERIMU.ino and upload it to your board
4. Send `@n` command from Arduino Serial Monitor.
5. Write Node(Joint) ID into your IMU. Send a letter from `a` to `r`. Node ID is from 0 to 17 so `a` means 0, `b` means 1 and `r` means 17.

The following table is correspondence of joint name, id and command.

|Joint Name           |ID  |command|
|---------------------|----|-------|
|HIPS                 |0   |@na    |
|ABDOMEN              |1   |@nb    |
|CHEST                |2   |@nc    |
|NECK                 |3   |@nd    |
|LEFT_HIP             |4   |@ne    |
|LEFT_KNEE            |5   |@nf    |
|LEFT_ANKLE           |6   |@ng    |
|RIGHT_HIP            |7   |@nh    |
|RIGHT_KNEE           |8   |@ni    |
|RIGHT_ANKLE          |9   |@nj    |
|LEFT_COLLAR          |10  |@nk    |
|LEFT_SHOULDER        |11  |@nl    |
|LEFT_ELBOW           |12  |@nm    |
|LEFT_WRIST           |13  |@nn    |
|RIGHT_COLLAR         |14  |@no    |
|RIGHT_SHOULDER       |15  |@np    |
|RIGHT_ELBOW          |16  |@nq    |
|RIGHT_WRIST          |17  |@nr    |

Now your MOTIONERIMU is ready.

[Back to top](#index)

<h2 id="wiki-Upload-mbed-program">Upload mbed program</h2>

1. Plug mbed to your Mac/PC and drag and drop `mbed/MOTIONERController_LPC1768.bin` and `mbed/settings.txt` to your mbed, which you should be able to see as a moutable drive on your computer.
2. Press reset button on mbed.

### Customize controller settings

We can change the network SSID and IP address for connecting to the MOTIONER Controller by editing the `mbed/settings.txt` file.  After editing this file, drag and drop it into your mbed folder.

- Line 1: MotionerNet > SSID created by PC/Mac to connect to Contoller.
- Line 2: 192
- Line 3: 168
- Line 4: 2
- Line 5: 1 > Line 2 ~ 4 combine to make the IP used by the MOTIONER application to connect to the Contoller. (e.g. 192.168.2.1)
- Line 6: 192
- Line 7: 168
- Line 8: 2
- Line 9: 103 > Line 6 ~9 combine to make the IP address for controller. 

**You need to change line 9 to any unique number except 0, 1 and 255 for connecting a subsequent controller.（e.g. 192.168.2.104)**

[Back to top](#index)

<h2 id="wiki-Setup-XBee-Wi-Fi">Setup XBee Wi-Fi</h2>

\* Windows only
\* If you are Mac user, you can setup your XBee Wi-Fi using Serial terminal software (e.g. [CoolTerm.app](http://freeware.the-meiers.org/)).

1. Make XBee Wi-Fi Explorer USB
    * XBee Wi-Fi spends a lot of power on start up. So a normal USB bus can't supply enough power. You should add up to 470uF capacitor between VCC and GND pins for [Sparkfun XBee Explorer USB](https://www.sparkfun.com/products/8687)

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/xbee_explorer.png)


2. Download the latest X-CTU from [Digi International](http://www.digi.com/support/kbase/kbaseresultdetl?id=2125) web site. 
    * Support > Diagnostics, Utilities and MIBs > X-CTU(from list) > Select this product > XCTU ver x.x.x.x installer.
3. Connect our XBee Wi-Fi Explorer USB in Windows. The FTDI USB serial driver should automatically install.
4. After installing the driver, launch X-CTU.
5. Make sure to select the correct com port in PC Settings tab. You can see our USB serial com port number with DeviceManager.
6. Set the baudrate to 9600 and Press Test/Query.
7. If modem connection is successful, then select ModemConfiguration tab.
8. Press Read button and open MOTIONERXBeeWiFi.profile
9. If you need to, set your own modem IP address (Default is 192.168.20.5).
10. Press Write button.
    * If this fails, check com port and baudrate in PC settings tab.
    * After writing the settings once, set the baudrate to 115200.

[Back to top](#index)

<h2 id="wiki-Prepare-cables">Prepare cables</h2>
Check [Parts List](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list) to check the correct length and the number of the cables. 

To make the cables, you need to do the following 18 times.

1. Cut 4 cables at the correct length.
2. Strip the edges of the cables.
3. Crimp JST PH contacts on the edges of the cables with a crimping tool.
4. Put the crimped edge into JST PH housing (Note: Please refer to a pin diagram below)

pin diagram  
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/cable.png)

[Back to top](#index)

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

