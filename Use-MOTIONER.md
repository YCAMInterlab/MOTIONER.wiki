|[Overview](./Overview)|[System](System)|[Make circuit](./Make-MOTIONER-IMU-and-Controller)|[Make case+strap](./Make-case-and-strap)|[Wear](./wear-MOTIONER)|[Use](./Use-MOTIONER)|[Buying list](./Parts-list)|[Downloads](./Downloads)|[RAM project](http://interlab.ycam.jp/en/projects/ram)|
|---------|---------|---------|---------|---------|---------|---------|---------|---------|


# Using MOTIONEr


<h3 id="wiki-index">Table of Contents</h3>

* [Connect all devices](#Connect-all-devices)
* [Setup Wi-Fi for your Mac or PC](#Setup-WiFi-for-your-Mac-or-PC)
* [Start using MOTIONER](#Start-using-MOTIONER)
* [Connect to other applications](#Connect-to-other-applications)
* [OSC format](#OSC-format)
* [Preferances](#Preferances)
* [Skeleton settings](#Skeleton-settings)

<h2 id="wiki-Connect-all-devices">Connect all devices</h2>

###Connect all IMUs and a controller as described below:###

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/CAN-bus-diagram.png)

###Correspondance between joint names on OSC and body parts:###

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/JointNames_osc.png)

[Back to top](#index)

<h2 id="Setup-WiFi-for-your-Mac-or-PC">Setup Wi-Fi for your Mac or PC</h2>

### Mac user

1. Click Wi-Fi icon on menu bar.

2. Choose Create Network...

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi0.png)

3. Type `MotionerNet` into Network Name. Set Security as `None`. Leave Channel as default.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi1.png)

4. Press `Create` button. Then Wi-Fi icon will change to the following icon.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi2.png)

5. Open up System Preferences.

6. Select the Network pane.

7. Select Wi-Fi from the side bar and press the `Advanced…` button.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi3.png)

8. Select the `TCP/IP` tab.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi4.png)

9. Select the `Configure IPv4` pull down menu and select `Manually`.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi5.png)

10.Enter `192.168.2.1` for the IPv4 Address.

11.Enter `255.255.0.0` for the Subnet Mask.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi6.png)


<!--
### Windows user
-->

[Back to top](#index)

<h2 id="Start-using-MOTIONER">Start using MOTIONER</h2>

1. Turn on your MOTIONER device. (Make sure it is supplied with **at least 7V and under 12V** from a battery or an AC/DC adapter).

2.Launch the MOTIONER application.

- Download from [here](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads).

3. Wait 8~10 seconds. If you have setup everything correctly, one Skeleton will be available in the 3D viewer of the MOTIONER application. If not, make sure your Wi-Fi settings and XBee Wi-Fi settings are correct. Also make sure that the mbed program was uploaded correctly.

4. Click the skeleton in the app, then stand **upright** and **face north** and press `CALIBRATE` button at right side in MOTIONER app (you might need an extra person to help you do this. **If your pose is wrong or you don't face north, we won't get good motion capture results.**

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/mot0.png)

5. If one of MOTIONER IMUs doesn't work, try unplugging and replugging the IMU cable.

[Back to top](#index)

<h2 id="Connect-to-other-applications">Connecting MOTIONER to other applications</h2>

### RAMDanceToolkit

1. Setup OSC OUT for MOTIONER application

  1. `HOST` is the Mac or PC IP address which is running RAM Dance Toolkit
  2. `PORT` is same value with int argument for ramInitialize(int);. This is 10000 by default.
  
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/mot1.png)
    
2. Setup RAMDanceToolkit by calling `ramInitialize()` in your app's `setup()` method.  The argument for ramInitialize() is the same value which typed into `OSC OUT|PORT` in the  MOTIONER application. Again, this is 10000 by default.
  
3. Try to draw an actor with the RAMDanceToolkit. More information about how to use the RAMDanceToolkit can be found on its [wiki](https://github.com/YCAMInterlab/RAMDanceToolkit/wiki/Overview).


### openFrameworks

You can use the [ofxMotioner](https://github.com/YoshitoONISHI/ofxMotioner) addon.

<!--
### Processing

### cinder

### MaxMSP

### Unity

### pd

### vvvv?

### MMD?

### Blender?

### Cinema4D?
-->

[Back to top](#index)

<h2 id="OSC-format">OSC data format</h2>

RAMDanceToolkit can receive Skeleton data as explained below.

The structure of each OSC message is:

**Key**: s: string,  i: int,  f: float

1. `s`: the actor name.
2. `i`: the number of nodes(= joints) in the message.
3. Array of nodes.
4. `f`: the message timestamp. The unit is seconds.

The arguments for each node are:

1. `s`: name of the node.
2. `fff`: (x, y, z) position of the node. The unit is centimeter.
3. `ffff`: angle-axis orientation of the node, stored as (angle, x, y, z). The unit for the angle is degrees.

The data will come into the follow address:

### Address:  
    /ram/skeleton  

An example OSC message might look like the following. 

### Messages:  
    <s "Cyril">,  
    <i 23>,  
    <s "JOINT_HIPS">,  
    <f 23.774281>,  
    <f 83.630417>,  
    <f -21.791327>,  
    <f 99.786324>,  
    <f -0.071969>,  
    <f 0.996277>,  
    <f -0.047467>,  
    <s "JOINT_ABDOMEN">,  
    <f 22.586700>,  
    <f 115.352150>,  
    <f -25.831305>,  
    <f 79.870132>,  
    <f 0.024014>,  
    <f 0.996834>,  
    <f -0.075795>,  
    <s "JOINT_CHEST">,  
    <f 26.360348>,  
    <f 155.143768>,  
    <f -27.376368>,  
    <f 80.399200>,  
    <f 0.156322>,  
    <f 0.979784>,  
    <f -0.124845>,  
    <s "JOINT_NECK">,  
    <f 29.619625>,  
    --  
    --  
    --  
    <s "JOINT_RIGHT_HAND">,  
    <f 17.659317>,  
    <f 83.167526>,  
    <f 1.005388>,  
    <f 0.000020>,  
    <f -0.105574>,  
    <f -0.992392>,  
    <f 0.063344>,  
    <f 38.589321>  
.  

[Back to top](#index)

<h2 id="Preferences">Preferences</h2>

<!-- ![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui0.png) -->

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui1.png)

- `PORT`: Incoming port for UDP socket which is using MOTIONER Controller. Normally we don't need to change this value.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui2.png)

- `1`: Start recording.
- `2`: Finish recording.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui3.png)

- `1`: Open file.
- `2`: Play.
- `3`: Pause.
- `4`: Stop.
- `5`: Toggle Loop.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui4.png)

- `1`: Toggle 3D Viewer. If we turn off 3D view, we can save some GPU resources.
- `2`: Save preferences.

[Back to top](#index)

<h2 id="Skeleton-settings">Skeleton settings</h2>

###To select a skeleton###

- Click a skeleton's bounding box in the 3D viewer.

### To selsct a joint###

- Click a joint of a skeleton in the 3D viewer.

###Skeleton general settings###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui5.png)

- `ENTER NAME`: Type in a name for the skeleton.
- `CALIBRATE`: Calibrate current skeleton. NOTE: **The actor should face north and stand still when clicking the CALIBRATE button.**
- Left button: Load a skeleton's settings.
-  Middle button: Save current skeleton's settings.
-  Right button: Save current skeleton's settings with another file name.

###Joint settings####
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui6.png)

1. Select a skeleton's joint.
2. Measures joint length of a actor and bone length. The unit is in centimeters.
- `DISABLE JOINT`: Stop capturing motion data for a selected joint.

###Global position settings###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui7.png)

- `RESET`: Move current skeleton's position to the slider's position.

###Additional settings###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui8.png)

- `OSC OUT`: Toggle current skeleton's OSC output.
- `DELETE`: Remove current skeleton.

[Back to top](#index)

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
