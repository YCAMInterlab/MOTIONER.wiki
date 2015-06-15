<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|---------|---------|---------|---------|---------|---------|---------|---------|---------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|

#基板(IMUとController)作成

<h3 id="wiki-index">目次</h3>

* [基板、パーツを注文する](#wiki-Order)
* [はんだステンシルマスクを作成する](#wiki-Solder-Stencil-mask)
* [実装](#wiki-Build)
* [Arduinoのスケッチをアップロードする](#wiki-Upload-Arduino-sketch)
* [キャリブレーションする](#wiki-Calibrate)
* [MOTIONER IMUファームウェアをアップロードする](#wiki-FormwareUpload)
* [mbedのプログラムをアップロードする](#wiki-Upload-mbed-program)
* [XBee Wi-Fiをセットアップする](#wiki-Setup-XBee-Wi-Fi)
* [ケーブルを作成する](#wiki-Prepare-cables)

<!-- * [Connect all devices](#Connect-all-devices) -->

<h2 id="wiki-Order">基板、パーツを注文する</h2>

1. パーツを注文します。詳しくは[パーツリスト](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list)を参照してください。
	* 基盤の実装注文を行う場合も、自作する場合も、各パーツとも多めに購入する事をお勧めします。

2. MOTIONERのEagleファイルをダウンロードし、お使いのPCBサービスで基板を注文してください。

<!--* 下記は[FusionPCB](http://www.seeedstudio.com/depot/fusion-pcb-service-p-835.html)サービスの場合の一例です。-->
* [FusionPCB](http://www.seeedstudio.com/depot/fusion-pcb-service-p-835.html)を利用する場合
    1. [seeedstudio.com](http://www.seeedstudio.com/)のサイトから[Eagleデザーンルール](http://www.seeedstudio.com/depot/datasheet/Fusion-eagle.zip)をダウンロードします。
    2. `MOTIONERIMU.brd`をEagleで開きます。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle4.png)
    3. `File > CAM Processor`を選択し、さらに`File > Open > Job…`を選択して`Fusion Eagle/Seeed_Gerber_Generater_v0r95_DrillAlign.cam`開きます。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle1.png)
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle2.png)
    4. `Process Job`ボタンをクリックします。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle3.png)
    5. 出力されたファイルの中から下記拡張しのファイルのみを集めて、一つのフォルダにまとめてzip形式で圧縮します。: `*.GTL` `*.GBL` `*.GTS` `*.GBS` `*.GTO` `*.GBO` `*.TXT`
    6. [FusionPCB site](http://www.seeedstudio.com/depot/fusion-pcb-service-p-835.html)のページに行き、`Choose File`ボタンをクリックします。 先ほどzip形式で圧縮したファイルを選択してアップロードしてください。
    7. PCB Thicknessは**0.8 mm**に、PCB Dimensionは**5x5cm**に、Quantityは少なくとも**20**以上で、必要に応じて増やしてください。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/fusion0.png)
    8. `Add to Cart`ボタンをクリックしてください。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/fusion2.png)
    9. 同様に`MOTIONERController.brd`のガーバーデータも作成します。手順は先ほどと同じです。
    10. こちらはPCB Thickness**1.0~1.2mm**程度に、PCB Dimensionは**10x10cm**、Quantityは10にしてください（実際に使用するのは1枚ですが、FusionPCBでは10枚からのオーダになります）。
    11. `Add to Cart`をクリックし、全ての注文を確定してください。
    12. 多くの場合は2週間程度で基板が到着します。

* [P板.com](http://www.p-ban.com/)を利用する場合
    * 基盤製造注文
        1. [P板.com](http://www.p-ban.com/)のページに行き、1-Click 見積もりボタンを押します。
        2. 以下の画像のように、記入欄に記入します。（製造枚数、リピート製造枚数、レジスト色は任意に設定してください）
            
            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pban0.png)
        3. コースを選んで注文手続きに進んでください。
        4. 注文手続きの際、製造ファイル登録の箇所でファイルを選択をクリックして、`MOTIONERIMU_pban.zip`をアップロードしてください。

    * 実装注文
        1. P板.comのページに行き、1-Click 見積もりボタンを押します。
        2. 基盤製造注文の記入に加えて、以下の画像のように記入してください。（実装枚数は任意に設定してください）

            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pban1.png)
        3. コースを選んで注文手続きに進んでください。
        4. 実装ファイル登録の箇所で、「部品リスト」では`MOTIONERIMU_pban_Implementation/partslist.xls`を、「実装図」では`MOTIONERIMU_pban_Implementation/MOTIONER+IMU_face layout.pdf`を、メタルマスク用ガーバーデータでは`MOTIONERIMU_pban_Implementation/fabricationData.zip`をアップロードしてください。

[トップに戻る](#wiki-index)

<h2 id="wiki-Solder-Stencil-mask">はんだステンシルマスクを作成する</h2>

* 基板に塗布するクリームはんだのマスク用のステンシルを作成します。

1. `circuit/eagle/v051/imu/MOTIONERIMU.brd`を開きます。
    
    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle4.png)
2. Eagleで`ULP`ボタンを押します。
    
    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle5.png)
3. `circuit/stencil/cream-dxf.ulp`を開きます。
    
4. "Run"ボタンを押します。`.dxf`ファイルが`circuit/eagle/v051/imu/`フォルダに出力されます。
    
    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/eagle0.png)
5. `MOTIONERNode-tcream.dxf`のみを利用します。 Adobe Illustratorなどの、カッティングマシーンが対応しているアプリケーションでファイルを開いてプリント（カット）してください。[cutting machine](http://silhouettejapan.jp/)。

<!--    
6. Cut paper with the cutting machine. ->Ask Naomi
-->
    
<h2 id="wiki-Build">実装</h2>
    
1. クリームはんだを基板に塗布します。
  1. クリームはんだを塗布する基板と同じ厚みの基板を四方に置き、しっかり中央の基板を挟み込んでから周囲の基板をテープで止めます。
  2. はんだマスクを基板の上に置いてテープで止めます。マスクの全ての穴から銀色のパターンが見える様に注意深く調節してください。
  4. スキージ等でクリームはんだを塗布します。多すぎず、少なすぎずなるべく一度に全てのパターンを塗りつぶします。
  5. 余分なはんだをスキージを縦にした状態で掻き取ります。力強くやり過ぎると必要なはんだまで無くなってしまい上手くいきません。
2. 全てのパーツを基板上に慎重に置いていきます。
    * Eagleの配線図とパーツリストを確認しながら全てのパーツを精密ピンセットで置いていきます。
    * 0.1uFのコンデンサなど、背が低く数の多いパーツから始めていく事をお勧めします。
    * LEDと各種ICには向きがあるため正しい向きに置く様に注意してください。
    * パーツを置いたらピンセットでパーツの上から軽く押さえて固定します。
    * もしチップ部品やICがパターンからずれてしまった場合はピンセットで優しくずらして位置を合わせます。特にMPU6050とHMC5883Lに関しては確実にパターンの中心にパーツを置く様にしてください。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/separate0.jpg)
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/put0.jpg)
    
3. ホットプレートで基板をリフローします。
    1. ホットプレートの上にパーツを乗せ終わった基板を置きます。
     
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/heat2.jpg)

    2. 180Cで3分間余熱（プレヒート）します。
    3. 温度を230Cに設定します。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/heat0.jpg)

    4. クリームはんだを観察します。
    
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/heat1.jpg)
        
    5. 何秒かするとクリームはんだが溶け始めます。
    6. すべてのはんだが溶け切ったら、30秒間待ってからホットプレートの電源を切り、冷えるまで待ちます。
    * 冷ます前に取り出す場合は、パーツがずれない様に注意してください。また、火傷に注意してください。
4. 全てのピンにはんだのブリッジがない事を確認します。隣りあったピンとはんだで繋がっていないかチェックします。
    * テスターで全てのICの隣り合ったピン同士を調べるのが簡単です。中にはパターン上で繋がっているピン同士もあるため配線図も参照してください。
     
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/check0.jpg)
    * もしはんだブリッジを見つけた場合ははんだ吸い取り線で取り除きます。

        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/check1.jpg)
5. ピンソケットを半田付けします。
    * 1x6ピン
    * 2x3ピン
    * 1x2ピン
    * 
        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/pcb/solder0.jpg)


[トップに戻る](#wiki-index)

<h2 id="wiki-Upload-Arduino-sketch">Arduinoのスケッチをアップロードする</h2>

### 準備

1. [Arduinoソフトウェア](http://arduino.cc/en/Main/Software)をインストールします。 詳しくは[Getting Started with  Arduino](http://arduino.cc/en/Guide/HomePage)を参照してください。
2. ◎お使いのPCの環境によってはFTDIドライバというソフトをインストールする必要があります。ArduinoをPCとUSBケーブルで接続した場合にPCがポートを認識できない場合は[FTDI社ウェブサイト](http://www.ftdichip.com/FTDrivers.htm)からドライバを入手してインストールしてください。
3. [MOTIONER Arduinoスケッチ](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads/MOTIONER_Arduino_sketches.zip)をダウンロードします。
4. `MOTIONER/Arduino/Libraries`フォルダをArduinoの`/Libraries`フォルダにコピーします。

### ATMega328P AUにブートローダーを書き込む

<!--1. "Arduino ISP"をArduino Duemilanoveを使って作成します。-->
<!--    1. 下記イメージのとおりにジャンプワイヤーをArduino Duemilanoveに繋ぎます。-->
<!--    2. 120Ωの抵抗を下記イメージの通りに差し込みます。-->
<!--  -->
<!--        ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/isp0.png)-->
<!--    3. 完成したArduino ISPをコンピュータに接続します。-->
<!--    4. メニューの`Tools > Board >`から`Arduino Duemilanove w/ ATMega328`を選択します。-->
<!--    5. 作成したArduino ISPのシリアルポートを`Tools > Board`から選択します。-->
<!--    6. メニューから`File > Examples > Arduino ISP`を選択します。-->
<!--    7. Arduino ISPスケッチが開かれるので、`File > Upload`を選択してスケッチをアップロードします。-->
<!--    * Duemilanove以外の種類のArduinoをお持ちの方は[こちら](http://arduino.cc/en/Tutorial/ArduinoISP)のリンクを参照してください。-->

1. "Arduino ISP"を作成します。
    1. Arduino Duemilanoveを使って作成する場合
        1. 下記イメージのとおりにジャンプワイヤーをArduino Duemilanoveに繋ぎます。
        2. 120Ωの抵抗を下記イメージの通りに差し込みます。
  
            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/isp0.png)
        3. 完成したArduino ISPをコンピュータに接続します。
        4. メニューの`Tools > Board >`から`Arduino Duemilanove w/ ATMega328`を選択します。
        5. 作成したArduino ISPのシリアルポートを`Tools > Board`から選択します。
        6. メニューから`File > Examples > Arduino ISP`を選択します。
        7. Arduino ISPスケッチが開かれるので、`File > Upload`を選択してスケッチをアップロードします。
    2. Arduino Unoを使って作成する場合
        1. 下記イメージのとおりにジャンプワイヤーをArduino Unoに繋ぎます。
        2. 10μFのコンデンサを下記のイメージ通りに差し込みます。

            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/isp1.png)
        ※ シールド基盤を作成しても良いでしょう
        3. 完成したArduino ISPをコンピュータに接続します。
        4. メニューの`Tools > Board >`から`Arduino Uno`を選択します。
        5. 作成したArduino ISPのシリアルポートを`Tools > Board`から選択します。
        6. メニューから`File > Examples > Arduino ISP`を選択します。
        7. Arduino ISPスケッチが開かれるので、`File > Upload`を選択してスケッチをアップロードします。

2. ブートローダーを書き込みます。
    1. MOTIONER IMUの2x3列のピンソケットにArduino ISPのジャンプワイヤーを接続します。
        * 上記図では茶色のケーブルがIMUの左側に来る様になっています。向きに注意してください。Arduino ISPのVCCから出ているワイヤーと、IMUのVCCを対応させる様に接続します。Eagleの配線図も参照してください。正しく接続されると、基板左下のMCP2551の隣のLEDが点灯します。
    2. `Tools > Board >`から`Arduino Pro or Pro Mini (5V, 16MHz) w/ ATMega328`を選択します。
    3. Arduino ISPのシリアルポートを選択します。
    4. `Tools > Programmer >`から`Arduino as ISP`を選択します。
    5. `Tools > Burn Bootloader`をクリックします。
        * ブートローダーが書き込まれるまでにしばらく時間が掛かります。

### テスト１(Arduinoとしての動作確認)

1. `Arduino/LEDandSerialDebug/LEDandSerialDebug.ino`スケッチをArduinoソフトウェアで開きます。
2.`Arduino Pro or Pro Mini (5V, 16MHz) w/ ATMega328`を`Tools > Board >`から選択します。
3. USB Mini Bケーブルと[FTDI Basic Breakout 5V](https://www.sparkfun.com/products/9716)を繋げてMOTIONER IMUをコンピュータに接続します。FTDI Basic Breakoutの向きに注意してください。正しく接続されるとLEDがひとつ点灯します。
4. 正しいシリアルポートを`Tools > Serial Port >`から選択します。
5. `File > Upload`を選択してIMUにスケッチをアップロードします。
6. 問題なくアップロードが完了すれば、IMUの右端、ATMega328Pの隣のLEDが点滅し始めます。
7. Arduinoソフトウェアのシリアルモニターを開き、ボーレートは57600を選択します。 "-- MOTIONERIMU LED and serial debug --"というログが表示されます。
8. これでMOTIONER IMUが問題なくArduino互換機として動作する事が確認出来ました。スケッチが書き込めない場合などは正しく動作していませんので、はんだブリッジやIC、LEDの向き等を確認してください。

### テスト2(CAN(Controller Area Networkの動作確認)

1. `Arduino/CANDebug/CANDebug.ino`スケッチをIMUにアップロードします。
2. Arduinoソフトウェアのシリアルモニターを開きます。
<!--3. "0x55 0xAA 0x00 0xFF…"といったがログが表示されていればCAN(Controller Area Network)が正しく動作しています。"0x00 0x00…"といったログ等の場合は正しく動作していませんので、はんだブリッジやICの向き等を確認してください。-->
3. "0x55 0xAA 0x00 0xFF…"といったがログが表示されていればCAN(Controller Area Network)が正しく動作しています。"0x00 0x00…"といったログ等の場合は正しく動作していません。Arduino ISPの作成から再度行ってください。また、自作の場合ははんだブリッジやICの向き等を確認してください。

### テスト3(IMUの各センサの動作確認)

1. `Arduino/IMUDebug/IMUDebug.ino`スケッチをIMUにアップロードします。
2. Arduinoソフトウェアのシリアルモニターを開きます。
3. シリアルモニターに表示されるログの末行に"calibration loaded from default values"と表示されていれば各センサーが正しく動作しています。
4. キャリブレーションセクションに移ってください。

<h2 id="wiki-Calibrate">キャリブレーションする</h2>
1. キャリブレーション用台座を作成する
    ※ 台座を作らずに手で回転させても、キャリブレーションを行うことはできます。
    1. 台座部分を作成します
        1. [360度回転サーボモーター](http://akizukidenshi.com/catalog/g/gM-01969/)、Arduino Uno、[タクトスイッチ](http://akizukidenshi.com/catalog/g/gP-02561/)、ジャンプワイヤー、[12kΩ抵抗](http://akizukidenshi.com/catalog/g/gR-25123/)、[ブレッドボード](http://akizukidenshi.com/catalog/g/gP-05294/)[クリップ](http://www.askul.co.jp/p/8484484/)、MDF(3㎜厚)を用意します。
        2. 下記イメージのように、MDFを切り出し、穴を開けて、張り合わせます。

            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate0.png)
        3. MDFとクリップを張り合わせます

            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate1.png)
        4.	MOTIONER IMUを[プラネジ、プラナット](http://akizukidenshi.com/catalog/g/gP-02743/)などで台座に固定します。
    2. 制御部分を作成します
        1. 下記のイメージのとおりに、ジャンプワイヤーで、サーボモーターとArduino Unoを繋ぎます。

            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate2.png)
        
        2. [MOTIONER_calibration_sketch_drawings](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_Arduino_sketches.zip) をダウンロードします。
        3. `MOTIONER_calibration_sketch_drawings/Arduino/Libraries`フォルダをArduinoの`/Libraries`フォルダにコピーします。
        4. `MOTIONER_calibration_sketch_drawings/Arduino/calibrationServo`フォルダを開けて、`calibrationServo.ino`を開きます。
        5. Arduino Unoをコンピュータに接続します。
        6. メニューの`Tools > Board >`から`Arduino Uno`を選択します。
        7. 正しいシリアルポートを`Tools > Board`から選択します。
        8. `File > Upload`を選択してスケッチをアップロードします。

2. キャリブレーションを行う
    1. MOTIONER IMUをMacまたはWindowsに接続します。
    2. `Arduino/IMUDebug/IMUDebug.ino`がMOTIONER IMUにアップロードされている事を確認します。
    3. `Processing/MagnCalibration/MagnCalibration.pde`を開きます。
        0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。
        1. 地磁気センサのキャリブレーションを行います。
        2. キャリブレーション用台座を使用する場合は、下記のイメージのようにMOTIONER IMUを取り付けたパーツをクリップではさみ、タクトスイッチを押して台座を1回転半以上回転させます。
        3. 回転させ終わったら、クリップで挟む場所を変えて、3カ所同じ事を行ってください。

            ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/Calibrate3.png)
        * このキャリブレーションの目標は最も大きな球体を描く事です。回転させるときにIMUを向けている方角によって大きさが変わるので注意してください。詳しくは [RazorAHRS Extended magnetometer calibration](https://dev.qu.tu-berlin.de/projects/sf-razor-9dof-ahrs/wiki/Tutorial)を参照してください。
        4. 十分な数の点が描画された事を確認したら、Enter/Returnキーを押します。キャリブレーションデータはMOTIONER IMUのEEPROMに保存されます。
        5. 上手く行かなかった場合は'r'キーでリセットできます。
    4. `Processing/AcceCalibration/AcceCalibration.pde`を開きます。
        0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。
        1. 加速度センサのキャリブレーションをします。
        2. キャリブレーション用台座を使用する場合は、`MagnCalibration`と同様に、MOTIONER IMUを回転させてください。
        ※ 純粋な重力をサンプリングするために、IMUを非常にゆっくりと全ての方向に回転させます。このキャリブレーションの目標はXYZ全ての軸で純粋な重力の最小値と最大値を取得する事です。
        3. Enter/Returnキーを押します。キャリブレーションデータはMOTIONER IMUのEEPROMに保存されます。
        4. 上手く行かなかった場合は'r'キーでリセットできます。
    5. `Processing/GyroCalibration/GyroCalibration.pde`を開きます。
        0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。
        1. ジャイロセンサのキャリブレーションを行います。
        2. IMUを絶対に動かない様にします。
        3. もし動かしてしまった時は`r`キーでいつでもリセットできます。
        4. 10秒ほど待ちます。
        5. Enter/Returnキーを押します。キャリブレーションデータはMOTIONER IMUのEEPROMに保存されます。
    6. `Processing/GyroCalibration/IMUVisualization.pde`を開きます。
        0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。
        1. 画面上に現れる赤い四角形が、MOTIONER IMUの動きに合わせて動いていたら成功です。
        2. 赤い四角形が全く動かない場合は、キャリブレーションを始めからやり直してください。

[トップに戻る](#wiki-index)

<h2 id="wiki-FormwareUpload">MOTIONERIMUファームウェアをアップロードする</h2>
<!--### MOTIONERIMUファームウェアをアップロードします。-->

1. Arduinoを立ち上げて、`Arduino Pro or Pro Mini (5V, 16MHz) w/ ATMega328`を`Tools > Board >`から選択します。
2. 正しいシリアルポートを`Tools > Serial Port >`から選択します。
3. `Open Arduino/MOTIONERIMU/MOTIONERIMU.ino`をアップロードします。
4. Arduinoのシリアルモニターを開き、`@n`コマンドをIMUに送信します。
5. ノード(関節、ジョイント)IDの入力待機状態になるので`a`~`r`までのいずれかの文字を送信してノードIDを設定します。IDは`a`から数えて順番に0-17に割り振られています。

各関節名と関節ID、コマンドの対応は下記の通りです。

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

これでMOTIONER IMUを使う準備ができました。

[トップに戻る](#wiki-index)

<!--<h2 id="wiki-Calibrate">キャリブレーションする</h2>-->
<!---->
<!--1. MOTIONER IMUをMacまたはWindowsに接続します。-->
<!--2. `Arduino/IMUDebug/IMUDebug.ino`がMOTIONER IMUにアップロードされている事を確認します。-->
<!--3. `Processing/MagnCalibration/MagnCalibration.pde`を開きます。-->
<!--    0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。-->
<!--    1. 地磁気センサのキャリブレーションを行います。-->
<!--        * このキャリブレーションの目標は最も大きな球体を描く事です。回転させるときにIMUを向けている方角によって大きさが変わるので注意してください。詳しくは [RazorAHRS Extended magnetometer calibration](https://dev.qu.tu-berlin.de/projects/sf-razor-9dof-ahrs/wiki/Tutorial)を参照してください。-->
<!--    3. 十分な数の点が描画された事を確認したら、Enter/Returnキーを押します。キャリブレーションデータはMOTIONER IMUのEEPROMに保存されます。-->
<!--    4. 上手く行かなかった場合は'r'キーでリセットできます。-->
<!--4. `Processing/AcceCalibration/AcceCalibration.pde`を開きます。-->
<!--    0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。-->
<!--    1. 加速度センサのキャリブレーションをします。-->
<!--    2. 純粋な重力をサンプリングするために、IMUを非常にゆっくりと全ての方向に回転させます。このキャリブレーションの目標はXYZ全ての軸で純粋な重力の最小値と最大値を取得する事です。-->
<!--    3. Enter/Returnキーを押します。キャリブレーションデータはMOTIONER IMUのEEPROMに保存されます。-->
<!--    4. 上手く行かなかった場合は'r'キーでリセットできます。-->
<!--5. `Processing/GyroCalibration/GyroCalibration.pde`を開きます。-->
<!--    0. スケッチの`SERIAL_PORT_NUM`を正しいポート番号に設定します。-->
<!--    1. ジャイロセンサのキャリブレーションを行います。-->
<!--    2. MUを固いテーブルの上などに寝かせて、絶対に動かない様にします。-->
<!--    3. もし動かしてしまった時は`r`キーでいつでもリセットできます。-->
<!--    4. 10秒ほど待ちます。-->
<!--    5. Enter/Returnキーを押します。キャリブレーションデータはMOTIONER IMUのEEPROMに保存されます。-->
<!---->
<!--[トップに戻る](#index)-->

<h2 id="wiki-Upload-mbed-program">mbedのプログラムをアップロードする</h2>

1. mbedをコンピュータに接続します。`mbed/MOTIONERController_LPC1768.bin`と`mbed/settings.txt`をフラッシュメモリとして認識されたmbedにドラッグアンドドロップします。
2. mbedのリセットボタンを押します。

###Controllerの設定のカスタマイズ###

`mbed/settings.txt`を編集することでControllerが接続するネットワーク、ControllerのIPアドレスなどを変更出来ます。変更が完了したら再度mbedにドラッグアンドドロップしてください。

- Line 1: MotionerNet > Controllerを接続するコンピュータで作成するSSIDです。
- Line 2: 192
- Line 3: 168
- Line 4: 2
- Line 5: 1 > Line 2 ~4はControllerを接続するコンピュータのIPアドレスです。(例では192.168.2.1)
- Line 6: 192
- Line 7: 168
- Line 8: 2
- Line 9: 103 > Line 6 ~9はControllerのIPアドレスです。**２代目以降のControllerではLine 9の数字を104や105など、Line 4、0、255以外の異なる値に変更する必要があります。（例:192.168.2.104）**



[トップに戻る](#wiki-index)

<h2 id="wiki-Setup-XBee-Wi-Fi">XBee Wi-Fiをセットアップする</h2>

\* Windowsのみ
\* Macユーザーの方はシリアルターミナルソフトを使う事でXBeeWiFiの設定を行う事が出来ます。(e.g. [CoolTerm.app](http://freeware.the-meiers.org/))

1. XBee Wi-Fi Explorer USBを作成します。
    * XBee Wi-Fiは起動時に大量の電力を消費します。その為モデムのリセットを防ぐ為に470uFのコンデンサを[sparkfun XBee Explorer USB](https://www.sparkfun.com/products/8687)のVCCとGNDピンの間に接続する必要があります。

    ![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/xbee_explorer.png)

2. 最新版のX-CTUをDigi Internationalのwebサイトの`Support > Diagnostics``Utilities and MIBs > X-CTU(from list) > Select this product > XCTU ver x.x.x.x installer`からダウンロードします。
3. 先ほど作成したXBee Wi-FiエクスプローラをWindowsに接続します。ドライバが自動的にインストールされます。
4. X-CTUを起動します。
5. 正しいcom portがPC Settingsタブで選択されているか確認します。Windowsのデバイスマネージャーから正しいCOMポートを確認する事が出来ます。
6. baudrateから9600を選択して`Test/Query`ボタンをクリックします。
7. モデムへの接続が確認出来たら、`ModemConfiguration`タブを選択します。
8. `Read`ボタンをクリックして、`/MOTIONER/XBee/MOTIONER_XBeeWiFi_settings.pro`を読み込みます。
9. 必要であればIPアドレスを変更します。(Default is 192.168.20.5).
10. `Write`ボタンをクリックします。
    * もし失敗したらcom portとbaudrateをPC settingsタブから確認します。
    * MOTIONER IMUのデフォルトのbaudrateは115200のため、一度書き込み終をした後はbaudrateから115200を選択する必要があります。

[トップに戻る](#wiki-index)

<h2 id="wiki-Prepare-cables">ケーブルを作成する</h2>
[パーツリスト](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list)にケーブルの本数と長さが記載されています。

下記行程を計18本分繰り返します。

1. 適切な長さにケーブルを切断します。
2. ケーブルの先端の被服をワイヤーストリッパーなどで剥きます。
3. JST PHコネクタ用コンタクトをケーブルに圧着工具で圧着します。
4. コンタクトを下記の図の順番の通りにPHコネクタに差し込みます。

ピン配列
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/cable.png)


[トップに戻る](#wiki-index)

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.


