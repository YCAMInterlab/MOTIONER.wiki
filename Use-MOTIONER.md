|[Overview](./Overview)|[System](System)|[Make circuit](./Make-MOTIONER-IMU-and-Controller)|[Make case+strap](./Make-case-and-strap)|[Wear](./wear-MOTIONER)|[Use](./Use-MOTIONER)|[Buying list](./Parts-list)|[Downloads](./Downloads)|[RAM project](http://interlab.ycam.jp/en/projects/ram)|
|---------|---------|---------|---------|---------|---------|---------|---------|---------|


# Use


<h3 id="wiki-index">index</h3>

* [Connect all devices](#Connect-all-devices)
* [Setup Wi-Fi for your Mac or PC](#Setup-WiFi-for-your-Mac-or-PC)
* [Start using MOTIONER](#Start-using-MOTIONER)
* [Connect to other applications](#Connect-to-other-applications)
* [OSC(OpenSoundControl) format](#OSC-format)
* [Preferances](#Preferances)
* [Skeleton settings](#Skeleton-settings)

<h2 id="wiki-Connect-all-devices">Connect all devices</h2>

###Connect all IMUs and a controller like the following diagram:###

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/CAN-bus-diagram.png)

###Correspondance between joint names on OSC and body parts:###

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/JointNames_osc.png)

[Back to top](#index)

<h2 id="Setup-WiFi-for-your-Mac-or-PC">Setup Wi-Fi for your Mac or PC</h2>

### Mac user

1.Click Wi-Fi icon on menu bar.

2.Choose Create Network...

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi0.png)

3.Type `MotionerNet` to Network Name. Set Security as `None`. Channel is anything.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi1.png)

4.Press `Create` button. Then Wi-Fi icon will change the following icon.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi2.png)

5.Open System Preferences.app in Applications folder.

6.Select Network pane.

7.Select Wi-Fi from side bar and press `Advanced…` button.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi3.png)

8.Press `TCP/IP` tab.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi4.png)

9.Press Configure IPv4 pull down menu and select `Manually`.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi5.png)

10.Enter `192.168.2.1` to IPv4 Address.

11.Enter `255.255.0.0` to Subnet Mask.

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi6.png)


<!--
### Windows user
-->

[Back to top](#index)

<h2 id="Start-using-MOTIONER">Start using MOTIONER</h2>

1.Turn on your MOTIONER device.(Make sure it is supplied **up to 7V and under 12V** from Battery or AC/DC adapter).

2.Launch MOTIONER application.

- Download from [here](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads_jp).

3.If you have been finished setup correctly, after 8~10 seconds, one Skeleton is available in 3D viewer into MOTIONER application. If not, make sure your Wi-Fi settings, XBee Wi-Fi settings and whether mbed program was uploaded correctly.

4.Click the skeleton into app, then stand **upright** and **face north** and press `CALIBRATE` button at right side in MOTIONER app(Probably this needs 2 people). **If your pose was wrong or you didn't face north, we cann't get good result as motion capture.**

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/mot0.png)

5.If one of MOTIONER IMUs didn't work, unplug and replug cable for the IMU.

[Back to top](#index)

<h2 id="Connect-to-other-applications">Connect to other applications</h2>

### RAM Dance Toolkit

1.Setup OSC OUT for MOTIONER application

  1. `HOST` is Mac or PC IP address which is running RAM Dance Toolkit
  2. `PORT` is same value with int argument for ramInitialize(int);.
  
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/mot1.png)
    
2.Setup RAM Dance Toolkit
    1. Call `ramInitialize()` in your app's `setup()` method.  The argument is same value which typed into `OSC OUT|PORT` in  MOTIONER application.
  
3.Try to draw actor with RAM Dance Tool Kit.


### openFrameworks

Just use [ofxMotioner](https://github.com/YoshitoONISHI/ofxMotioner).

<!--
### Processing

### cinder

### MaxMSP

### Unity

### pd

### vvvvv?

### MMD?

### Blender?

### Cinema4D?
-->

[Back to top](#index)

<h2 id="OSC-format">OSC(OpenSoundControl) format</h2>

Skeleton data is sent as a series of nodes in a single OSC message.

The structure of each OSC message is:

1. `s`: the actor name.
2. `i`: the number of nodes(= joints) in the message.
3. Array of nodes.
4. `f`: the message timestamp. The unit is seconds.

The arguments for each node are:

1. `s`: name of the node.
2. `fff`: (x, y, z) position of the node. The unit is centimeter.
3. `ffff`: angle-axis orientation of the node, stored as (angle, x, y, z). The unit for the angle is degrees.

Actual OSC message from MOTIONER is like the following.  
### Address:  
    /ram/skeleton  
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

<h2 id="Preferances">Preferances</h2>

<!-- ![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui0.png) -->

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui1.png)

- `PORT`: Incoming port for UDP socket which is using MOTIONER Controller. Normally we need not to change this value.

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

- `1`: Toggle 3D Viewer. If we tern off 3D view, we can save some GPU resources.
- `2`: Save preferances.

[Back to top](#index)

<h2 id="Skeleton-settings">Skeleton settings</h2>

###To select a skeleton###

- Click a skeleton's bounding box into 3D viewer.

### To selsct a joint###

- Click a joint for a skeleton into 3D viewer.

###Skeleton general settings###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui5.png)

- `ENTER NAME`: Type skeleton's name as you like.
- `CALIBRATE`: Calibrate current skeleton. NOTE: **The actor should face towards north and keep stand still when we click CALIBRATE button.**
- Left button: Load a skeleton's settings.
-  Middle button: Save current skeleton's settings.
-  Middle button: Save current skeleton's settings with another file name.

###Joint settings####
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui6.png)

1. Select a skeleton's joint.
2. Mesure joint length of a actor and type bone length. The unit is centimeter.
- `DISABLE JOINT`: Stop capture motion for selected joint.

###Global position settings###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui7.png)

- `RESET`: Move current skeleton's position to the above slider's position.

###Additional settings###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui8.png)

- `OSC OUT`: Toggle current skeleton's OSC output.
- `DELETE`: Remove current skeleton.

[Back to top](#index)

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
