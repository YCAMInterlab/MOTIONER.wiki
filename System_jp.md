|          |          |          |          |
|----------|----------|----------|----------|
|[Home](https://github.com/YCAMInterlab/MOTIONER/wiki/Home)|[概要](https://github.com/YCAMInterlab/MOTIONER/wiki/Overview_jp)|[IMUとControllerを作成する](https://github.com/YCAMInterlab/MOTIONER/wiki/Make-MOTIONER-IMU-and-Controller_jp)|[ケースとストラップを作成する](https://github.com/YCAMInterlab/MOTIONER/wiki/Make-case-and-strap_jp)|
|[装着する](https://github.com/YCAMInterlab/MOTIONER/wiki/wear-MOTIONER_jp)|[使用する](https://github.com/YCAMInterlab/MOTIONER/wiki/Use-MOTIONER_jp)|[パーツリスト](https://github.com/YCAMInterlab/MOTIONER/wiki/Parts-list_jp)|[ダウンロード](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads_jp)|[RAMDanceToolkit - YCAM InterLab](http://interlab.ycam.jp/)|

#システム構成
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
