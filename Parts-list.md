<link href="https://github.com/YCAMInterlab/MOTIONER/wiki/github.css" rel="stylesheet"></link>

This is the parts list for the current setup of MOTIONER. please give us your feedbacks if you know better ways/parts to build it.

### MOTIONERIMU  
18x MOTIONERIMU are needed to capture a whole body. 

<table border="1" width="300" cellspacing="0" cellpadding="5" >
<tr>
<th>Parts</th><th>Type</th><th>Package</th><th>Amount</th><th>Index on PCB board</th><th>our supplyer</th><th>Notes</th>
</tr>
<tr><td>Microcontroller      </td><td>ATMega328P                   </td><td>AU        </td><td>18        </td><td>U1             </td><td>[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=atmega328p+au)                                                             </td><td>[Digi-Key(US) ](http://www.digikey.com/product-search/en?x=-1043&y=-71&lang=en&site=us&KeyWords=atmega328p+au)</td><td></tr>
<tr><td>Gyro + Accelerometer </td><td>MPU6050                      </td><td>-         </td><td>18        </td><td>U4             </td><td>[InvenSense(JP)　デバイス購入](http://www.invensense.com/jp/mems/gyro/sixaxis.html)                                                                            </td><td>[InvenSense(EN) buy device](http://www.invensense.com/mems/gyro/mpu6050.html)</td><td></tr>
<tr><td>3Axis digital compass</td><td>HMC5883L                     </td><td>-         </td><td>18        </td><td>U5             </td><td>[Digi-Key(JP)](http://www.digikey.jp/product-search/ja/sensors-transducers/magnetic-sensors-hall-effect-digital-switch-linear-compass-ics/1967232?k=HMC5883L)</td><td>[Digi-Key(US) ](http://www.digikey.com/product-search/en/sensors-transducers/magnetic-sensors-hall-effect-digital-switch-linear-compass-ics/1967232?k=hmc5883l)| </td><td>    </tr>
<tr><td>CAN controller       </td><td>MCP2515                      </td><td>TSSOP     </td><td>18        </td><td>U6             </td><td>[Digi-Key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=MCP2515+tssop)                                                 </td><td>[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=MCP2515+tssop)</td><td></tr>
<tr><td>CAN transceiver      </td><td>MCP2551                      </td><td>SOIC      </td><td>18        </td><td>U7             </td><td>[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)                                                              </td><td>[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)</td><td></tr>
<tr><td>Voltage Regulators   </td><td>MIC5205/3.3V                 </td><td>-         </td><td>18        </td><td>U3             </td><td>[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+3.3)                                                               </td><td>[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+3.3)</td><td></tr>
<tr><td>Voltage Regulators   </td><td>MIC5205/5.0V                 </td><td>-         </td><td>18        </td><td>U2             </td><td>[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+5.0)                                                               </td><td>[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+5.0)</td><td></tr>
<tr><td>Resistors            </td><td>120Ω / ERJS03J121V           </td><td>0603(1608)</td><td>18        </td><td>R9             </td><td>[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204594/)</td><td>                                                                   </td><td></tr>
<tr><td>Resistors            </td><td>1kΩ / ERJS03J102V            </td><td>0603(1608)</td><td>36        </td><td>R1,4           </td><td>[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204847/)</td><td>                                                                   </td><td></tr>
<tr><td>Resistors            </td><td>4.7kΩ / ERJS03J472V          </td><td>0603(1608)</td><td>36        </td><td>R2,3           </td><td>[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5205014/)</td><td>                                                                   </td><td></tr>
<tr><td>Resistors            </td><td>10kΩ / ERJS03J103V           </td><td>0603(1608)</td><td>72        </td><td>R5-9           </td><td>[RS-online](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5205115/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>15pF / GRM1882C1H150JA01D    </td><td>0603(1608)</td><td>36        </td><td>C20,21         </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140666/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>2.2nF / GRM1882C1H222JA01D   </td><td>0603(1608)</td><td>18        </td><td>C9             </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140925/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>10nF / GRM188B11H103KA01D    </td><td>0603(1608)</td><td>18        </td><td>C10            </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0146658/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>0.1uF / GRM188B31H104KA92D   </td><td>0603(1608)</td><td>198       </td><td>C3,6-9,11,14-19</td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482557/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>0.22uF / GRM188B11C224KA01D  </td><td>0603(1608)</td><td>18        </td><td>C5             </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0141108/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>4.7uF / GRM188B31A475KE15D   </td><td>0603(1608)</td><td>54        </td><td>C1,2,4         </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482430/)</td><td>                                                                   </td><td></tr>
<tr><td>Capacitors           </td><td>10uF / TMK316BJ106KL-T       </td><td>1206(3216)</td><td>36        </td><td>C12,13         </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/6406814/)</td><td>                                                                   </td><td></tr>
<tr><td>LEDs                 </td><td>-                            </td><td>0603(1608)</td><td>36        </td><td>LED1,2         </td><td>[Akiduki](http://akizukidenshi.com/catalog/g/gI-03982/)                                                                                                      </td><td>[spec](http://akizukidenshi.com/download/OSBL1608C1A.pdf)</td><td></tr>
<tr><td>Break Away Female Hea</td><td>ers|2.54mm machine pin       </td><td>-         </td><td>9(252pins)</td><td>JP1,6,8        </td><td>[SparkFun](https://www.sparkfun.com/products/743)|</td><td>                                                                                                  </td><td></tr>
<tr><td>Resonator / 16MHz    </td><td>CERALOCK 16MHz / CSTCE16M0V53</td><td>3-SMD     </td><td>18        </td><td>Y1             </td><td>[RS-online](http://jp.rs-online.com/web/p/ceramic-resonators/0283949/)                                                                                       </td><td>*[Digi-key](http://www.digikey.com/product-search/en?x=-1087&y=-71&lang=en&site=us&KeyWords=CSTCE16M0V53)</td><td></tr>
<tr><td>Crystal / 16MHz      </td><td>FA-238 16MHz                 </td><td>4-SMD     </td><td>18        </td><td>Y2             </td><td>[Akiduki](http://akizukidenshi.com/catalog/g/gP-02457/)                                                                                                      </td><td>*[Digi-Key](http://www.digikey.com/product-search/en?mpart=FA-238%2016.0000MB-C3&vendor=114)</td><td></tr>
<tr><td>Male pins 4pin       </td><td>S4B-PH-K-S                   </td><td>2mm pitch </td><td>36        </td><td>JP1,7          </td><td>[Marutsu](http://www.marutsu.co.jp/shohin_54956/)                                                                                                            </td><td>*[Digi-key](http://goo.gl/9Y1wc)</td><td></tr>
</table>
*Just for the reference outside Japan. We didn't buy/check them, but it seems they are the same parts(or can be alternative options).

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

*Just for the reference outside Japan. We didn't buy or check them, but it seems they are the same parts(or can be alternative options).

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
* Length : 100mm - 1200mm for each joints
* Connector housing : JST PHR-4, [sengoku](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=3DJ2-TDDY), *[Digi-key](http://www.digikey.com/product-detail/en/PHR-4/455-1164-ND/608606)
* Connector contact : JST SPH-002T-P0.5S, [sengoku](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=4DP2-TDDX), *[Digi-key](http://www.digikey.com/product-detail/en/SPH-002T-P0.5S/455-1127-1-ND/527358)
 
*Just for the reference outside Japan. We didn't buy/check them, but it seems they are the same parts(or can be alternative options).


### Case and base

* Base  
Countersunk head bolt M4, 1cm length x 72  
Nut M4 x 72  
Plexigrass(acrylic board)  

* Case(Vacuum forming)  
Sheet of plastic 300 x 450mm x 0.5mm x 3, [ACRYSUNDAY PG-1 S 0.5:PET](http://www.acrysunday.co.jp/products/pla_bord/06.html#1), [Yahoo shopping](http://store.shopping.yahoo.co.jp/diy-tool/a51-0418.html)  
see check [wikipedia](http://en.wikipedia.org/wiki/Vacuum_forming)  and [google](https://www.google.co.jp/search?q=vacuum+forming+plastic) for materials also.


### Strap
* stretch velcro 25mm width (loop side), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/emukai120801.html)
* stretch velcro 50mm width (loop side), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/emukai120803.html)
* normal velcro (hook side), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/3.html)

### Tools

Parts                    |Amount |Notes                                                       |
-------------------------|-------|----------------------------------------------------------|
Solder paste(Lead Free)  |1      |[SparkFun](https://www.sparkfun.com/products/10605)       |
hotplate (*1)            |1      |[Amazon](http://www.amazon.co.jp/gp/product/B0016V45MG)   |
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
Sewing machine(*3)       |1      |To make straps|
Laser cutter(*4)         |1      |To make bases|
Drill press(*5)          |1      |To make bases|
Countersink bit for a drill press | 1 |To make countersunk hole|

(*1) Adjustable temperature, up to 230C in maximum, flat plate, glass cover.

(*2) If possible.

(*3) Needle and thread also work.

(*4) Milling machine(like roland MDX series) also works.

