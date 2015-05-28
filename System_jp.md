<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|---------|---------|---------|---------|---------|---------|---------|---------|---------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|

#システム
MOTIONERシステムは全身の動きをキャプチャするために、18個の 慣性計測装置(IMU)と、ひとつのコントローラーデバイス、それらを身体に装着するためのストラップと、MacOSXとWindowsで動作するアプリケーションで構成されています。

### IMU
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/IMU.jpg)


### Controller
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/Controller.jpg)

### ストラップ
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/Strap.jpg)

### MOTIONERアプリケーション
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/MOTIONERApp.png)

### システムダイアグラム
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/SytemChart.png)  
MOTIONERアプリケーション上でOSCの送信先のIPアドレスとポートを設定する事で、ローカルホストや、その他のネットワーク上のどのコンピュータへでも動きのデータを送信する事が出来ます。

### IMUの構成
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Overview/IMU-diagram.png)

### Controllerの構成
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Overview/Controller-diagram.png)

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.