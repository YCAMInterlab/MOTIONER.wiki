|[Overview](./Overview)|[System](System)|[Make circuit](./Make-MOTIONER-IMU-and-Controller)|[Make case+strap](./Make-case-and-strap)|[Wear](./wear-MOTIONER)|[Use](./Use-MOTIONER)|[Buying list](./Parts-list)|[Downloads](./Downloads)|[RAM project](http://interlab.ycam.jp/en/projects/ram)|
|---------|---------|---------|---------|---------|---------|---------|---------|---------|


# Buying list(Parts / Material)


This is the parts list for the current version of MOTIONER.

If you have any suggestions or recommendations on better parts or ways to build MOTIONER, please let us know!

### MOTIONERIMU  
18x MOTIONERIMU units are needed to capture a whole body. 

|Parts                |Type                         |Package    |Amount      |Index on PCB board |our supplyer  |Notes   |
|---------------------|-----------------------------|-----------|------------|-------------------|--------------|--------|
|Microcontroller      |ATMega328P                   |AU         |18          |U1                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=atmega328p+au)|[Digi-Key(US) ](http://www.digikey.com/product-search/en?x=-1043&y=-71&lang=en&site=us&KeyWords=atmega328p+au)|
|Gyro + Accelerometer |MPU6050                      |-          |18          |U4                 |[InvenSense(JP)　デバイス購入](http://www.invensense.com/jp/mems/gyro/sixaxis.html)|[InvenSense(EN) buy device](http://www.invensense.com/mems/gyro/mpu6050.html)|
|3Axis digital compass|HMC5883L                     |-          |18          |U5                 |[Digi-Key(JP)](http://www.digikey.jp/product-search/ja/sensors-transducers/magnetic-sensors-hall-effect-digital-switch-linear-compass-ics/1967232?k=HMC5883L)|[Digi-Key(US) ](http://www.digikey.com/product-search/en/sensors-transducers/magnetic-sensors-hall-effect-digital-switch-linear-compass-ics/1967232?k=hmc5883l)|      
|CAN controller       |MCP2515                      |TSSOP      |18          |U6                 |[Digi-Key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=MCP2515+tssop)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=MCP2515+tssop)|
|CAN transceiver      |MCP2551                      |SOIC       |18          |U7                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)|
|Voltage Regulators   |MIC5205/3.3V                 |-          |18          |U3                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+3.3)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+3.3)|
|Voltage Regulators   |MIC5205/5.0V                 |-          |18          |U2                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+5.0)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+5.0)|
|Resistors            |120Ω / ERJS03J121V           |0603(1608) |18          |R9                 |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204594/)||
|Resistors            |1kΩ / ERJS03J102V            |0603(1608) |36          |R1,4               |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204847/)||
|Resistors            |4.7kΩ / ERJS03J472V          |0603(1608) |36          |R2,3               |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5205014/)||
|Resistors            |10kΩ / ERJS03J103V           |0603(1608) |72          |R5-9               |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5205115/)||
|Capacitors           |15pF / GRM1882C1H150JA01D    |0603(1608) |36          |C20,21             |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140666/)||
|Capacitors           |2.2nF / GRM1882C1H222JA01D   |0603(1608) |18          |C9                 |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140925/)||
|Capacitors           |10nF / GRM188B11H103KA01D    |0603(1608) |18          |C10                |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0146658/)||
|Capacitors           |0.1uF / GRM188B31H104KA92D   |0603(1608) |198         |C3,6-9,11,14-19    |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482557/)||
|Capacitors           |0.22uF / GRM188B11C224KA01D  |0603(1608) |18          |C5                 |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0141108/)||
|Capacitors           |4.7uF / GRM188B31A475KE15D   |0603(1608) |54          |C1,2,4             |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482430/)||
|Capacitors           |10uF / TMK316BJ106KL-T       |1206(3216) |36          |C12,13             |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/6406814/)||
|LEDs                 |-                            |0603(1608) |36          |LED1,2             |[Akiduki](http://akizukidenshi.com/catalog/g/gI-03982/)|[spec](http://akizukidenshi.com/download/OSBL1608C1A.pdf)|
|Break Away Female Headers|2.54mm machine pin           |-          |9(252pins)           |JP1,6,8            |[SparkFun](https://www.sparkfun.com/products/743)||
|Resonator / 16MHz    |CERALOCK 16MHz / CSTCE16M0V53|3-SMD      |18          |Y1                 |[RS-online](http://jp.rs-online.com/web/p/ceramic-resonators/0283949/)|*[Digi-key](http://www.digikey.com/product-search/en?x=-1087&y=-71&lang=en&site=us&KeyWords=CSTCE16M0V53)|
|Crystal / 16MHz      |FA-238 16MHz                 |4-SMD      |18          |Y2                 |[Akiduki](http://akizukidenshi.com/catalog/g/gP-02457/)|*[Digi-Key](http://www.digikey.com/product-search/en?mpart=FA-238%2016.0000MB-C3&vendor=114)|
|Male pins 4pin       |S4B-PH-K-S                   |2mm pitch  |36           |JP1,7              |[Marutsu](http://www.marutsu.co.jp/shohin_54956/)|*[Digi-key](http://goo.gl/9Y1wc)|
*These are just a reference if you are outside of Japan. We didn't buy/check them, but they seem similar to the same parts (or can be alternative options).

### MOTIONERController  
1x MOTIONERController is needed to gather data from IMUs and send them via wifi.  

|Parts                  |Type                        |Package    |Amount    |Index on PCB board |our supplyer |Notes      |
|-----------------------|----------------------------|-----------|----------|-------------------|-------------|-----------|
|CAN transceiver        |MCP2551                     |SOIC       |3         |IC1,3,6            |[Digi-Key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=mcp2551+soic)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)|
|CAN controller         |MCP2515                     |SOIC       |1         |IC7                |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=MCP2515+soic)|[Digi-Key(US) ](http://www.digikey.com/product-search/en?x=-1119&y=-71&lang=en&site=us&KeyWords=MCP2515+soic)|
|Voltage Regulator      |AZ1086H-5.0 / 5V1.5A        |SOT-223-3  |1         |IC8                |[Akiduki](http://akizukidenshi.com/catalog/g/gI-02503/)|*[Digi-Key](http://www.digikey.com/scripts/dksearch/dksus.dll?FV=fff40027%2Cfff80182%2Cc00001&k=sot+223&vendor=0&mnonly=0&newproducts=0&ptm=0&fid=0&quantity=0&PV129=1)|
|Wi-Fi module           |XBee Wi-Fi                  |-          |1         |U9                 |[Sengoku](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-0FDE)|*[MOUSER](http://jp.mouser.com/ProductDetail/Digi-International/XB24-WFPIT-001/?qs=sGAEpiMZZMtbbFRYSpBbW17OwPV%252b3FUq)|
|mbed                   |LPC1768                     |-          |1         |KIT1               |[sparkfun](https://www.sparkfun.com/products/9564)||
|Crystal / 16MHz        |FA-238 16MHz                |4-SMD      |1         |Y2                 |[Akiduki](http://akizukidenshi.com/catalog/g/gP-02457/)|*[Digi-Key](http://www.digikey.com/product-search/en?mpart=FA-238%2016.0000MB-C3&vendor=114)|
|Capacitors             |15pF / GRM1882C1H150JA01D   |0603(1608) |2         |C12,14             |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140666/)||
|Capacitors             |0.1uF / GRM188B31H104KA92D  |0603(1608) |6         |C6,9-11,15,18      |[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482557/)||
|Capacitors             |47uF / EEE-FP1V470AP        |Panasonic D|2         |C1,3               |[Digi-key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=PCE4552CT-ND)|[spec](http://industrial.panasonic.com/www-data/pdf/ABA0000/ABA0000CE114.pdf) , [Digi-Key(US) ](http://www.digikey.com/product-detail/en/EEE-FP1V470AP/PCE4552CT-ND/1701051)|
|Capacitors             |470uF / EEE-FP1E471AP       |Panasonic G|1         |C17                |[Digi-key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=EEE-FP1E471AP)|[spec](http://industrial.panasonic.com/www-data/pdf/ABA0000/ABA0000CE114.pdf), [Digi-key(US) ](http://www.digikey.com/product-detail/en/EEE-FP1E471AP/PCE4440CT-ND/1246020)|
|Resistors              |120Ω / ERJS03J121V          |0603(1608) |3         |R2,5,10            |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204594/)||
|Resistors              |1kΩ / ERJS03J102V           |0603(1608) |4         |R1,3,14,15         |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204847/)||
|Resistors              |10kΩ / ERJ3GEYJ103V         |0603(1608) |5         |R8,9,11-13         |[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/7325656/)||
|LEDs                   |-                           |0603(1608) |4         |LED1-4             |[Akiduki](http://akizukidenshi.com/catalog/g/gI-03982/)|[spec](http://akizukidenshi.com/download/OSBL1608C1A.pdf)|
|Female Headers         |2.54mm 25pin socket         |-          |2         |KIT1               |[Sengoku](https://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=25TM-AMJV)|*[SparkFun](https://www.sparkfun.com/products/115)|
|Female Headers         |2mm 10pin XBee Socket       |-          |2         |U9                 |[Sengoku](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-0DKX)|*[SparkFun](https://www.sparkfun.com/products/8272)|
|                       |2.1mm/5.5mm DC Jack         |-          |1         |J1                 |[Akiduki](http://akizukidenshi.com/catalog/g/gC-00077/)|*[SparkFun](https://www.sparkfun.com/products/119)|
|Slide switch           |-                           |-          |1         |S2                 |[Akiduki](http://akizukidenshi.com/catalog/g/gP-02736/)|[spec](http://akizukidenshi.com/download/SS12D01G4.pdf)|
|Male Header right angle|2pin x 3                    |-          |1         |JP1,JP5,JP6        |[Akiduki](http://akizukidenshi.com/catalog/g/gC-01627/)|*[SparkFun](https://www.sparkfun.com/products/553)|
|Jumper 2pin            |-                           |-          |3         |JP1,JP5,JP6        |[Akiduki](http://akizukidenshi.com/catalog/g/gP-03687/)|*[SparkFun](https://www.sparkfun.com/products/9044)|
|Male pins 4pin         |S4B-PH-K-S                  |2mm pitch  |6         |JP2-4,7-9          |[Marutsu](http://www.marutsu.co.jp/shohin_54956/)|*[Digi-key](http://goo.gl/9Y1wc)|

<!-- JST PH connector, B2B-PH-K-S x 2, http://www.marutsu.co.jp/shohin_46624/ -->

*These are just a reference if you are outside of Japan. We didn't buy/check them, but they seem similar to the same parts (or can be alternative options).

### Other
Parts                    |Amount |URL          |
-------------------------|-------|-------------|
FTDI Basic Breakout - 5V |1      |[SparkFun](https://www.sparkfun.com/products/9716)|
Jumper Wires M/M         |6      |[SparkFun](https://www.sparkfun.com/products/9387)|
Battery(1.2V, 2500mAh)   |6      |[SparkFun](https://www.sparkfun.com/products/335)|
Battery holder 6xAA      |1      |[Adafruit](http://www.adafruit.com/products/248)|
Battery charger 4xAA     |2      |[SparkFun](https://www.sparkfun.com/products/10052)|

### Cable
* AWG   : 28 (we're using [SUMITOMO ELECTRIC UL STYLE 1430LF, CSA TYPE REW(XLPVC)](http://www.sei.co.jp/ewp/J/products/detail/pdf/1_10.pdf))
* Sectional area of conductor : 0.05mm<sup>2</sup> - 0.22mm<sup>2</sup> (to use with the following connector contact)
* Pins  : 4
* Amount : 18
* Length : Make sure to choose the right length cables for your bone length. Generally it's between 100mm and 1200mm for each joint.
* Connector housing : JST PHR-4, [sengoku](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=3DJ2-TDDY), *[Digi-key](http://www.digikey.com/product-detail/en/PHR-4/455-1164-ND/608606)
* Connector contact : JST SPH-002T-P0.5S, [sengoku](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=4DP2-TDDX), *[Digi-key](http://www.digikey.com/product-detail/en/SPH-002T-P0.5S/455-1127-1-ND/527358)
 
*These are just a reference if you are outside of Japan. We didn't buy/check them, but they seem similar to the same parts (or can be alternative options).

### Case and base

* Base  
Countersunk head bolt M4, 1cm length x 72  
Nut M4 x 72  
Plexiglass (acrylic board)  

* Case(Vacuum forming)  
Sheet of plastic 300 x 450mm x 0.5mm x 3, [ACRYSUNDAY PG-1 S 0.5:PET](http://www.acrysunday.co.jp/products/pla_bord/06.html#1), [Yahoo shopping](http://store.shopping.yahoo.co.jp/diy-tool/a51-0418.html)  
Check [Wikipedia](http://en.wikipedia.org/wiki/Vacuum_forming)  and [Google](https://www.google.co.jp/search?q=vacuum+forming+plastic) for suggested materials and instructions.


### Strap
* stretch velcro 25mm width (loop side), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/emukai120801.html)
* stretch velcro 50mm width (loop side), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/emukai120803.html)
* normal velcro (hook side), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/3.html)

### Tools

Parts                    |Amount |Notes                                                       |
-------------------------|-------|----------------------------------------------------------|
Solder paste (Lead Free)  |1      |[SparkFun](https://www.sparkfun.com/products/10605)       |
Hotplate (*1)            |1      |[Amazon](http://www.amazon.co.jp/gp/product/B0016V45MG)   |
Precision pinset         |1      |[goot](http://www.goot.co.jp/detail.html?id=131&p=1&c=79)|
0.3mm solder             |1      |                                                          |
1.0mm solder             |1      |                                                          |
Soldering iron (30W)     |1      |                                                          |
Wet wipes                |1      |                                                          |
Squeegee                 |1      |                                                          |
Desoldering braid        |1      |                                                          |
Nippers                  |1      |                                                          |
Cutting machine          |1      |[Silhouette CAMEO](http://silhouettejapan.jp/)|
Flux                     |1      |                                                          |
Low-melting solder (*2)  |1      |                                                          |
Crimping tool            |1      |[SparkFun](https://www.sparkfun.com/products/10219) for cable|
Sewing machine (*3)      |1      |To make straps|
Laser cutter (*4)        |1      |To make bases|
Drill press (*5)         |1      |To make bases|
Countersink bit for a drill press | 1 |To make countersunk hole|

(*1) Adjustable temperature, up to 230C in maximum, flat plate, glass cover.

(*2) If possible.

(*3) Needle and thread also work.

(*4) Milling machine(like roland MDX series) also works.


--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
