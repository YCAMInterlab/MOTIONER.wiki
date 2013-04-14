* [Home](https://github.com/YCAMInterlab/MOTIONER/wiki/Home)
* [概要](https://github.com/YCAMInterlab/MOTIONER/wiki/Overview_jp)
* [IMUとControllerを作成する](https://github.com/YCAMInterlab/MOTIONER/wiki/Make-MOTIONER-IMU-and-Controller_jp)
* [ケースとストラップを作成する](https://github.com/YCAMInterlab/MOTIONER/wiki/Make-case-and-strap_jp)
* [装着する](https://github.com/YCAMInterlab/MOTIONER/wiki/wear-MOTIONER_jp)
* [使用する](https://github.com/YCAMInterlab/MOTIONER/wiki/Use-MOTIONER_jp)
* [パーツリスト](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list_jp)
* [ダウンロード](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads_jp)
* [RAMDanceToolkit - YCAM InterLab](http://interlab.ycam.jp/)

# MOTIONER
# 概要

* [トップ](#Top)
* [ライセンス](#Licenses)
* [システム](#System)
  
<h2 id="Top">Low cost open source inertial motion capture system</h2>
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/MOTIONER.jpg)

<!--
MOTIONERは、YCAM InterLabと大西義人により山口情報芸術センター(YCAM)でRAM(Reactor for Awareness in Motion)プロジェクトの為に開発されたオープンソースで低価格の慣性式モーションキャプチャシステムです。
MOTIONERを利用する事で身体の動きをリアルタイムでキャプチャしたり、レコーディング、プレイバックすることが可能です。
またキャプチャされたデータはOSC(OpenSoundControl)プロトコルでネットワーク越しに送信することが出来ます。
MOTIONERはopenFrameworksをベースに開発されたRAM Dance Toolkitで素早く利用することが出来ます。
MOTIONERはThe Forsythe Company所属のダンサーである安藤洋子やその他のダンサーのフィードバックを受けて共同で開発されました。
MOTIONERは軽く、低ストレスで、低レイテンシーです。
また慣性式センサーであるため服の内側に装着する事が可能です。
-->

<!--
MOTIONER is a low cost inertial motion capture system developed for the RAM project(Reactor for Awareness in Motion) at Yamaguchi Center for Arts in Media (YCAM) by Yoshito Onishi and YCAM InterLab. Using MOTIONER, you can capture in real time, record and playback body movements, and send the data via OSC messages over a network. MOTIONER is designed to work with RAM Dance Toolkit using openFrameworks, and will work with creative coding environments that provide OSC. MOTIONER is developed in collaboration with Yoko Ando (The Forsythe Company) and other dancers. MOTIONER is a light weight, low-stress, and low latency system. Because it's an inertial system, the sensors can be attached either inside or on the outside of clothing.
-->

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
Copyright 2012-2013 YCAMInterLab and Yoshito Onishi

<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">MOTIONER pcb board, vacuum case and strap</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.<br />Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="http://github.com/YCAMInterlab/MOTIONER" rel="dct:source">http://github.com/YCAMInterlab/MOTIONER</a>.



<h2 id="System">システム構成</h2>
MOTIONERシステムは全身の動きをキャプチャするために、18個の 慣性計測装置(IMU)と、ひとつのコントローラーデバイス、それらを身体に装着するためのストラップと、MacOSXとWindowsで動作するアプリケーションで構成されています。

### IMU
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/IMU.JPG)
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Overview/IMU-diagram.png)

### Controller
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/Controller.jpg)
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Overview/Controller-diagram.png)

### ストラップ
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/Strap.jpg)

### MOTIONERアプリケーション
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/MOTIONERApp.png)

### システムダイアグラム
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/SytemChart.png)  
MOTIONERアプリケーション上でOSCの送信先のIPアドレスとポートを設定する事で、ローカルホストや、その他のネットワーク上のどのコンピュータへでも動きのデータを送信する事が出来ます。