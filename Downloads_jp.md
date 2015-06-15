<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|---------|---------|---------|---------|---------|---------|---------|---------|---------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|

## ダウンロード
### アプリケーション

詳しくは[こちら](https://github.com/YCAMInterlab/MOTIONER/wiki/Use-MOTIONER_jp)を参照してください。 

* [MOTIONER 1.1.01 for OSX](http://interlab.ycam.jp/wp-content/uploads/2015/02/MOTIONER-app_osx_v1_1_01.zip)
 (10.7+, 5MB, updated on 9 Feb 2015)
* [MOTIONER 1.1.01 for Windows](http://interlab.ycam.jp/wp-content/uploads/2015/02/MOTIONER-app_win_v1_1_01.zip)
(Windows 7+, 5.5MB, updated on 18 Feb 2015)

Windowsバージョンをご使用になる場合で、Visual Studio 2012がインストールされていない場合は、[Visual C++ 再頒布可能パッケージ](https://www.microsoft.com/ja-JP/download/details.aspx?id=30679)をインストールする必要があります。言語を選択し、x86バージョンのものをインストールしてください。

### モーションデータ(.mot)

MOTIONERアプリケーションでレコーディングしたベーシックな動きのデータです。

[ダウンロード](http://interlab.ycam.jp/wp-content/uploads/2015/02/MOTIONER_MOT_SAMPLE_FILES.zip)

### ハードウェア
詳しくは[こちら](https://github.com/YCAMInterlab/MOTIONER/wiki/Make-MOTIONER-IMU-and-Controller_jp)を参照してください。

* [XBee Wi-Fi settings](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_XBeeWiFi_settings.pro) (MOTIONER controller用)
* [mbed binary](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MotionerController_LPC1768.bin) (MOTIONER controller用)
* [Arduino sketch](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_Arduino_sketches.zip) (MOTIONER IMUのテストとキャリブレーション、ファームウェアの書き込み用)
* [MOTIONER calibration sketches](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_Arduino_sketches.zip)
* [Processing sketch](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_v051_Processing_sketches.zip) (MOTIONER IMUのキャリブレーションとヴィジュアライズ用)
* [Schematics(pdf)](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_v051_schematics_PDF.zip)
* [Eagle files](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_v051_Eagle.zip) (PCB基板注文用)
* [Solder stencil mask](https://github.com/YCAMInterlab/MOTIONER/wiki/downloads/MOTIONER_v051_IMU_solder_stencil.zip) (MOTIONER IMUの作成用)
* [drawing of MOTIONER base](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make_Case/MOTIONER-Base.pdf) (MOTIONERケースのベース図面)
* [Ordering foundational material](https://github.com/YCAMInterlab/MOTIONER/downloads/MOTIONERIMU_pban.zip)（P板.comへの基盤製造注文用データ）
* [Ordering implementation material](https://github.com/YCAMInterlab/MOTIONER/downloads/MOTIONERIMU_pban_Implementation.zip)（P板.comへの実装注文用データ）


### フルソースコードパッケージ

[MOTIONER_v1_1_0.zip](http://interlab.ycam.jp/wp-content/uploads/2015/02/MOTIONER_full_source_package.zip)
(Mac OS 10.7+, Windows7+, 19.1MB)


### 過去のリリース

過去のリリースは[other releases](other releases)に保存されています。


<h2 id="Licenses">ライセンス</h2>

### ソフトウェア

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

### Arduino、Processing スケッチとmbedソースコード

Copyright 2012-2013 YCAMInterLab and Yoshito Onishi

MOTIONER Arduino sketch and mbed code by YCAM InterLab and Yoshito Onishi are licensed under the 
[GNU GPL(General Public License) v3.0](http://www.gnu.org/licenses/gpl.html)

### ハードウェア
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">MOTIONER hardware related documents (Schematics, Eagle files, Solder Stencil Mask, Drawing of MOTIONER base, MOTIONER pcb board, vacuum case and strap)</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.