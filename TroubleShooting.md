|[Overview](./Overview)|[System](System)|[Make circuit](./Make-MOTIONER-IMU-and-Controller)|[Make case+strap](./Make-case-and-strap)|[Wear](./wear-MOTIONER)|[Use](./Use-MOTIONER)|[Buying list](./Parts-list)|[Downloads](./Downloads)|[RAMproject](http://interlab.ycam.jp/en/projects/ram)|
|---------|---------|---------|---------|---------|---------|---------|---------|---------|

|[Troubleshooting](./TroubleShooting)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|

#Troubleshooting List

### Issues with Starting MOTIONER （after you power it on)

|Error Message                    |Possible Reasons                 |Solution 1                            |Solution 2                            |
|----------------------------|-----------------------------|---------------------------------|---------------------------------|
|MOTIONER IMU doesn't light up|・MOTIONER IMU connection failed<br>・MOTIONER IMU cable is missing<br>・MOTIONER IMU cable is disconnected<br>・MOTIONER IMU is broken|Replace the cable|Replace the broken MOTIONER IMU|
|Multiple MOTIONER IMUs won't light up when connected|・A connection to the MOTIONER Controller is missing<br>・A MOTIONER controller cable is disconnected<br>・A MOTIONER IMU that is connected to the MOTIONER controller has failed<br>・There is a connection failure witin the MOTIONER controller|Carefully inspect the connections between the MONITOR IMUs and the MONITOR Controller |・Replace the cables<br>・Replace the connections between the MONITOR IMU and Monitor Controller|
|There is no light throughout entire MOTIONERIMU system|・The battery is dead<br>・The MOTIONER controller's power connection has failed|Replace the battery|Replace the MOTIONER controller|


### Calibration
|Error Message                    |Possible Reasons                 |Solution 1                            |Solution 2                            |
|----------------------------|-----------------------------|---------------------------------|---------------------------------|
|Some of the MOTIONERIMUs are lighting up, but data is not being sent to the MONITOR application|MOTIONER IMU's power reset has failed|Turn the MOTIONER controller on and off|Disconnect and reconnect the cables connecting the MOTIONER IMU to the MOTIONER Controller|
|Motion data coming into the application looks choppy|The battery power is low|Replace the battery|-|
|Some of the joins are moving arbritrarily fast on the application screen|The setting of the node numbers didn't work correctly|・Check the MONITOR IMU node number (via the Arduino Serial port)<br>・Fix how the node numbre is written for the MONITOR IMU|Replace the MOTIONER IMU|
|When trying to turn the MOTIONER Controller on and off, you can't control a MOTIONER IMU|・The battery is low<br>・The MOTIONER IMU has failed|Replace the battery|Replace the MOTIONER IMU|
|Some parts are  moving slowly when you're not moving|・The position is fixed<br>・The MOTIONER IMU has failed|Uncheck the fixed position setting so it is not fixed|Replace the MOTIONER IMU|
|Some parts move freely without any motion from the user|・A cable connecting a MONITOR IMU to the MONITOR Controller is missing or broken<br>・The MOTIONER IMU has failed|Replace the cable|Replace the MOTIONER IMU|
|The movement looks twisted|・The calibration with the gyroscope orientation sensor wasn't very good or is not working correctly<br>・The cable for the  MOTIONER IMU used on the back is missing or broken<br>・The MOTIONER IMU for the back has failed|Redo the calibration in a different location|・Make sure the cable for the MOTIONER IMU for the back is connected and is working. Replace if necessary|
|A bone is unable to bend forward|・The waist, back or chest is missing a MOTIONER IMU connection <br>・The waist, back or chest MOTIONER IMU connection is bad|Check the appropriate MOTIONER IMU for a bad or missing cable|Replace the appropriate MOTIONER IMU|


### General MOTIONER Use
|Error Message                    |Possible Reasons                |Solution 1                     |
|----------------------------|-----------------------------|---------------------------------|
|Cannot record motion data|If you are trying to record data, make sure there is a folder called "motion" in your data folder|Create a "motion" folder in your data folder|
|The motioner display is alternating between two actors' motion data|There are duplicate actor names|Change one of the names so that all actor's have unique IDs|

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

