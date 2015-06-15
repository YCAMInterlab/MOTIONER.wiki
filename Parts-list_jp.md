<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|---------|---------|---------|---------|---------|---------|---------|---------|---------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|


#購入リスト

### MOTIONER IMU  
全身をキャプチャするためには計18個のIMUが必要です。

|パーツ                |値/型番                       |パッケージ   |個数　    　 |Eagleファイル内でのインデックス |注文先  |備考   |
|---------------------|-----------------------------|-----------|------------|-------------------|--------------|--------|
|マイクロコントローラ      |ATMega328P                   |AU         |18          |U1                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=atmega328p+au)|[Digi-Key(US) ](http://www.digikey.com/product-search/en?x=-1043&y=-71&lang=en&site=us&KeyWords=atmega328p+au)|
|６軸ジャイロ+加速度 |MPU6050                      |-          |18          |U4                 |[InvenSense(JP)　デバイス購入](http://www.invensense.com/jp/mems/gyro/sixaxis.html)|[InvenSense(EN) buy device](http://www.invensense.com/mems/gyro/mpu6050.html)|
|3軸デジタルコンパス|HMC5883L                     |-          |18          |U5                 |[Digi-Key(JP)](http://www.digikey.jp/product-search/ja/sensors-transducers/magnetic-sensors-hall-effect-digital-switch-linear-compass-ics/1967232?k=HMC5883L)|[Digi-Key(US) ](http://www.digikey.com/product-search/en/sensors-transducers/magnetic-sensors-hall-effect-digital-switch-linear-compass-ics/1967232?k=hmc5883l)|      
|CANコントローラ       |MCP2515                      |TSSOP      |18          |U6                 |[Digi-Key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=MCP2515+tssop)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=MCP2515+tssop)|
|CANトランシーバ      |MCP2551                      |SOIC       |18          |U7                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)|
|レギュレーター   |MIC5205/3.3V                 |-          |18          |U3                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+3.3)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+3.3)|
|レギュレーター   |MIC5205/5.0V                 |-          |18          |U2                 |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+5.0)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mic5205+5.0)|
|抵抗            |120Ω / ERJS03J121V           |0603(1608) |18          |R9                 |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204594/)||
|抵抗            |1kΩ / ERJS03J102V            |0603(1608) |36          |R1,4               |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204847/)||
|抵抗            |4.7kΩ / ERJS03J472V          |0603(1608) |36          |R2,3               |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5205014/)||
|抵抗            |10kΩ / ERJS03J103V           |0603(1608) |72          |R5-8               |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5205115/)||
|コンデンサ           |15pF / GRM1882C1H150JA01D    |0603(1608) |36          |C20,21             |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140666/)||
|コンデンサ           |2.2nF / GRM1882C1H222JA01D   |0603(1608) |18          |C9                 |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140925/)||
|コンデンサ           |10nF / GRM188B11H103KA01D    |0603(1608) |18          |C10                |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0146658/)||
|コンデンサ           |0.1uF / GRM188B31H104KA92D   |0603(1608) |198         |C3,6-8,11,14-19    |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482557/)||
|コンデンサ           |0.22uF / GRM188B11C224KA01D  |0603(1608) |18          |C5                 |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0141108/)||
|コンデンサ           |4.7uF / GRM188B31A475KE15D   |0603(1608) |54          |C1,2,4             |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482430/)||
|コンデンサ           |10uF / TMK316BJ106KL-T       |1206(3216) |36          |C12,13             |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/6406814/)||
|LED                 |-                            |0603(1608) |36          |LED1,2             |[秋月電子](http://akizukidenshi.com/catalog/g/gI-03982/)|[spec](http://akizukidenshi.com/download/OSBL1608C1A.pdf)|
|基板連結用ピンソケット|2.54mm machine pin           |-          |9(252pins)           |JP1,6,8            |[SparkFun](https://www.sparkfun.com/products/743)||
|発振子 / 16MHz    |CERALOCK 16MHz / CSTCE16M0V53|3-SMD      |18          |Y1                 |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-resonators/0283949/)|*[Digi-key](http://www.digikey.com/product-search/en?x=-1087&y=-71&lang=en&site=us&KeyWords=CSTCE16M0V53)|
|水晶発振子 / 16MHz      |FA-238 16MHz                 |4-SMD      |18          |Y2                 |[秋月電子](http://akizukidenshi.com/catalog/g/gP-02457/)|*[Digi-Key](http://www.digikey.com/product-search/en?mpart=FA-238%2016.0000MB-C3&vendor=114)|
|オスコネクタ       |S4B-PH-K-S                   |2mm pitch  |36           |JP1,7              |[Marutsu](http://www.marutsu.co.jp/shohin_54956/)|*[Digi-key](http://goo.gl/9Y1wc)|
*日本国外で購入する場合の参考です。これらのパーツではテストしていませんが、同じか互換性のある物です。

### MOTIONER Controller  
各IMUで取得したデータを取りまとめWi-Fi経由でコンピュータに送信する為に、1台のControllerが必要です。

|パーツ                  |値/種類                      |パッケージ   |個数 　   |Eagleファイル上でのインデックス |注文先 |備考      |
|-----------------------|----------------------------|-----------|----------|-------------------|-------------|-----------|
|CANトランシーバ        |MCP2551                     |SOIC       |3         |IC1,3,6            |[Digi-Key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=mcp2551+soic)|[Digi-Key(US) ](http://www.digikey.com/scripts/dksearch/dksus.dll?vendor=0&keywords=mcp2551+soic)|
|CANコントローラ        |MCP2515                     |SOIC       |1         |IC7                |[Digi-Key(JP)](http://www.digikey.jp/scripts/dksearch/dksus.dll?vendor=0&keywords=MCP2515+soic)|[Digi-Key(US) ](http://www.digikey.com/product-search/en?x=-1119&y=-71&lang=en&site=us&KeyWords=MCP2515+soic)|
|レギュレータ      |AZ1086H-5.0 / 5V1.5A        |SOT-223-3  |1         |IC8                |[秋月電子](http://akizukidenshi.com/catalog/g/gI-02503/)|*[Digi-Key](http://www.digikey.com/scripts/dksearch/dksus.dll?FV=fff40027%2Cfff80182%2Cc00001&k=sot+223&vendor=0&mnonly=0&newproducts=0&ptm=0&fid=0&quantity=0&PV129=1)|
|Wi-Fiモジュール           |XBee Wi-Fi                  |-          |1         |U9                 |[千石電商](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-0FDE)|*[MOUSER](http://jp.mouser.com/ProductDetail/Digi-International/XB24-WFPIT-001/?qs=sGAEpiMZZMtbbFRYSpBbW17OwPV%252b3FUq)|
|mbed                   |LPC1768                     |-          |1         |KIT1               |[sparkfun](https://www.sparkfun.com/products/9564)||
|水晶発振子 / 16MHz        |FA-238 16MHz                |4-SMD      |1         |Y2                 |[秋月電子](http://akizukidenshi.com/catalog/g/gP-02457/)|*[Digi-Key](http://www.digikey.com/product-search/en?mpart=FA-238%2016.0000MB-C3&vendor=114)|
|コンデンサ             |15pF / GRM1882C1H150JA01D   |0603(1608) |2         |C12,14             |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/0140666/)||
|コンデンサ             |0.1uF / GRM188B31H104KA92D  |0603(1608) |6         |C6,9-11,15,18      |[RSオンライン](http://jp.rs-online.com/web/p/ceramic-multilayer-capacitors/7482557/)||
|電解コンデンサ             |47uF / EEE-FP1V470AP        |Panasonic D|2         |C1,3               |[Digi-key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=PCE4552CT-ND)|[spec](http://industrial.panasonic.com/www-data/pdf/ABA0000/ABA0000CE114.pdf) , [Digi-Key(US) ](http://www.digikey.com/product-detail/en/EEE-FP1V470AP/PCE4552CT-ND/1701051)|
|電解コンデンサ             |470uF / EEE-FP1E471AP       |Panasonic G|1         |C17                |[Digi-key(JP)](http://www.digikey.jp/product-search/ja?x=-1118&y=-76&lang=ja&site=jp&KeyWords=EEE-FP1E471AP)|[spec](http://industrial.panasonic.com/www-data/pdf/ABA0000/ABA0000CE114.pdf), [Digi-key(US) ](http://www.digikey.com/product-detail/en/EEE-FP1E471AP/PCE4440CT-ND/1246020)|
|抵抗              |120Ω / ERJS03J121V          |0603(1608) |3         |R2,5,10            |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204594/)||
|抵抗              |1kΩ / ERJS03J102V           |0603(1608) |4         |R1,3,14,15         |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/5204847/)||
|抵抗              |10kΩ / ERJ3GEYJ103V         |0603(1608) |5         |R8,9,11-13         |[RSオンライン](http://jp.rs-online.com/web/p/surface-mount-fixed-resistors/7325656/)||
|LEDs                   |-                           |0603(1608) |4         |LED1-4             |[秋月電子](http://akizukidenshi.com/catalog/g/gI-03982/)|[spec](http://akizukidenshi.com/download/OSBL1608C1A.pdf)|
|メス ピンソケット         |2.54mm 25pin socket         |-          |2         |KIT1               |[千石電商](https://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=25TM-AMJV)|*[SparkFun](https://www.sparkfun.com/products/115)|
|メス ピンソケット         |2mm 10pin XBee Socket       |-          |2         |U9                 |[千石電商](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-0DKX)|*[SparkFun](https://www.sparkfun.com/products/8272)|
|                       |2.1mm/5.5mm DC Jack         |-          |1         |J1                 |[秋月電子](http://akizukidenshi.com/catalog/g/gC-00077/)|*[SparkFun](https://www.sparkfun.com/products/119)|
|スライドスイッチ           |-                           |-          |1         |S2                 |[秋月電子](http://akizukidenshi.com/catalog/g/gP-02736/)|[spec](http://akizukidenshi.com/download/SS12D01G4.pdf)|
|直角オスピンヘッダ|2pin x 3                    |-          |1         |JP1,JP5,JP6        |[秋月電子](http://akizukidenshi.com/catalog/g/gC-01627/)|*[SparkFun](https://www.sparkfun.com/products/553)|
|2ピン ピンソケット            |-                           |-          |3         |JP1,JP5,JP6        |[秋月電子](http://akizukidenshi.com/catalog/g/gP-03687/)|*[SparkFun](https://www.sparkfun.com/products/9044)|
|4ピン オス コネクタ         |S4B-PH-K-S                  |2mm pitch  |6         |JP2-4,7-9          |[Marutsu](http://www.marutsu.co.jp/shohin_54956/)|*[Digi-key](http://goo.gl/9Y1wc)|

<!-- JST PH connector, B2B-PH-K-S x 2, http://www.marutsu.co.jp/shohin_46624/ -->

*日本国外で購入する場合の参考です。これらのパーツではテストしていませんが、同じか互換性のある物です。

### その他
パーツ                    |個数 |URL          |
-------------------------|-------|-------------|
FTDI Basic Breakout - 5V |1      |[SparkFun](https://www.sparkfun.com/products/9716)|
Jumper Wires M/M         |6      |[SparkFun](https://www.sparkfun.com/products/9387)|
Battery(1.2V, 2500mAh)   |6      |[SparkFun](https://www.sparkfun.com/products/335)|
Battery holder 6xAA      |1      |[Adafruit](http://www.adafruit.com/products/248)|
Battery charger 4xAA     |2      |[SparkFun](https://www.sparkfun.com/products/10052)|

### ケーブル
* AWG	: 28 (例:[SUMITOMO ELECTRIC UL STYLE 1430LF, CSA TYPE REW(XLPVC)](http://www.sei.co.jp/ewp/J/products/detail/pdf/1_10.pdf))
* 導体断面積 : 0.05mm<sup>2</sup> - 0.22mm<sup>2</sup> (使用するコネクタコンタクトにあわせてあります)
* 芯数 	: 4
* 本数　	: 18
* 長さ	: 各関節間の長さに合わせて適切な長さの物を用意します。一般的にはそれぞれの関節によって、100mmから1200mmの長さです。
* コネクタ ハウジング : JST PHR-4, [千石電商](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=3DJ2-TDDY), *[Digi-key](http://www.digikey.com/product-detail/en/PHR-4/455-1164-ND/608606)
* コネクタ コンタクト : JST SPH-002T-P0.5S, [千石電商](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=4DP2-TDDX), *[Digi-key](http://www.digikey.com/product-detail/en/SPH-002T-P0.5S/455-1127-1-ND/527358)
 
*日本国外で購入する場合の参考です。これらのパーツではテストしていませんが、同じか互換性のある物です。


### ケース

* 土台
更木ねじボルト M4, 1cm  x 72  
ナット M4 x 72<br />
プレキシグラス(アクリルボード)

* 真空成形
プラスチックシート 300 x 450mm x 0.5mm x 3, [ACRYSUNDAY PG-1 S 0.5:PET](http://www.acrysunday.co.jp/products/pla_bord/06.html#1), [Yahoo shopping](http://store.shopping.yahoo.co.jp/diy-tool/a51-0418.html) 

下記リンクも参考にしてください。
* [Vacuum forming at Wikipedia](http://en.wikipedia.org/wiki/Vacuum_forming)
* [Vacuum forming at Google](https://www.google.co.jp/search?q=vacuum+forming+plastic) 


### ストラップ
* 伸縮性マジックテープ25mm幅 (ループ), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/emukai120801.html)
* 伸縮性マジックテープ50mm幅 (ループ), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/emukai120803.html)
* 通常のマジックテープ (フック), [emukai](http://store.shopping.yahoo.co.jp/emukai-t/3.html)

### 工具等

パーツ                    |個数    |追記                                                       |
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

(*1) 温度調節が出来て、最高温度が230℃以上に設定出来、プレート面が平でガラス蓋の物が望ましい。

(*2) もし手に入るようであれば。

(*3) 針と糸を使って手縫いでも可。

(*4) フライス盤(roland MDXシリーズ等)でも作成可。


--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

