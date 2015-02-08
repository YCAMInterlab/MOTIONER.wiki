<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|---------|---------|---------|---------|---------|---------|---------|---------|---------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|

#使用

<h3 id="wiki-index">目次</h3>

* [全てのデバイスを接続する](#Connect-all-devices)
* [MacまたはPCでWiFiの設定をする](#Setup-WiFi-for-your-Mac-or-PC)
* [MOTIONERを使う](#Start-using-MOTIONER)
* [他のアプリケーションや環境に接続する](#Connect-to-other-applications)
* [OSC(OpenSoundControl)フォーマット](#OSC-format)
* [環境設定](#Preferances)
* [スケルトン設定](#Skeleton-settings)

<h2 id="wiki-Connect-all-devices">全てのデバイスを接続する</h2>

###下記図のとおりに各IMUとコントローラーをケーブルで接続してください。###

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Make-MOTIONER-IMU-and-Controller/CAN-bus-diagram.png)

###体の部位とMOTIONERアプリケーション内やOSCメッセージでの関節名との対応は下記の通りです。###

![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/JointNames_osc.png)

[トップに戻る](#index)

<h2 id="Setup-WiFi-for-your-Mac-or-PC">MacまたはPCでWiFiの設定をする</h2>

### Macユーザー

1.メニューバーのWiFiアイコンをクリックします。

2.`ネットワークを作成…`を選択します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi0.png)

3. ネットワーク名に`MotionerNet`と入力してください。セキュリティは`None`にしてください。チャンネルはどれでも大丈夫です。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi1.png)

4.`Create`をクリックしてください。WiFiのアイコンが下記イメージに変わります。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi2.png)

5.アプリケーションフォルダ内にあるシステム環境設定を開いてください。

6.ネットワークを選択してください。

7.サイドバーからWiFiを選択し、`詳細…`をクリックしてください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi3.png)

8.`TCP/IP`タブを選択してください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi4.png)

9.IPv4の構成は`手入力`を選択してください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi5.png)

10.IPv4アドレスには`192.168.2.1`と入力してください。

11.サブネットマスクには`255.255.0.0`と入力してください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/wifi6.png)


<!--
### Windows user
-->

[トップに戻る](#index)

<h2 id="Start-using-MOTIONER">MOTIONERを使う</h2>

1.MOTIONERデバイス(IMUとController)の電源を入れてください.(Controllerに**7Vカら12V**の間の電圧でバッテリーもしくはACアダプタから正しく電源が供給されているか確認してください)。

2.MOTIONERアプリケーションを立ち上げます。

- [こちら](https://github.com/YCAMInterlab/MOTIONER/wiki/Downloads_jp)からダウンロードしてください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/ss0.png)

3.全てのセットアップが正しく出来ていた場合、デバイスに電源を投入してから約8~10秒後に、アプリケーション内の3Dビューにスケルトンが表示されます。
接続時はまだキャリブレーションされていない状態なので、下記画像の様に崩れたスケルトンが表示されます。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/calibaration0.png)

4.スケルトンが表示されたら、そのスケルトンをマウスでクリックします。スーツの装着者は **まっすぐ北を向き、両手を降ろして直立** した状態で待機します。ウインドウ右端の方にあるパネルから`Calibration`ボタンをクリックします。 **装着者が正しいポージングを取っていなかった場合、装着者の動きと画面内のスケルトンの動きが上手く対応しません** 。確実に北を向いて直立しているか確かめてください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/calibaration1.png)

5.もし正しく動作しないMOTIONER IMUがあった場合、そのIMUの直前のケーブルを抜き差ししてみてください。

[トップに戻る](#index)

<h2 id="Connect-to-other-applications">他のアプリケーションや環境に接続する</h2>

### RAM Dance Toolkit

1.MOTIONERアプリケーションでOSCの設定をします。

  1. `Host` RAM Dance Toolkitで使用するMacやWindowsのIPアドレスです。
  2. `port` RAM Dance Toolkitの`ramInitialize()`メソッドの引数と同じ値にしてください。
  
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/mot1.png)
    
2.RAM Dance Toolkitの設定
    1. `ramInitialize()`の引数の値をMOTIONERアプリケーションのOSC OUT設定のポート番号と同じにしてください。
  
3.アクターを描画します。


### openFrameworks

[ofxMotioner](https://github.com/YoshitoONISHI/ofxMotioner)を使用する事で簡単にopenFrameworks上でMOTIONERを利用する事が出来ます。詳しくはリンク先のREADE.mdに記載されています。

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

[トップに戻る](#index)

<h2 id="OSC-format">OSC(OpenSoundControl)フォーマット</h2>

スケルトンのデータは連続したノードの情報として、ひとつのOSCメッセージにまとめて送信されます。

各OSCメッセージの構成は下記の通りです。

1. `s`: アクター(スケルトン)の名前
2. `i`: メッセージに含まれるノード（関節、ジョイント）の合計数と同じ値
3. ノード情報の配列
4. `f`: 動きをキャプチャした時点のタイムスタンプ(秒)

各ノード情報の構成は下記です。

1. `s`: ノード名
2. `fff`: ノードの絶対位置(ベクトル)。各値の順番は(x, y, z)。単位はセンチメートル。
3. `ffff`: ノードの絶対角度(クォータニオン), 各値の順番は(angle, x, y, z)。角度の単位は度。

実際のデータのサンプルは下記の通りです。
### アドレス:  
    /ram/skeleton  
### メッセージ:  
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

[トップに戻る](#index)

<h2 id="Preferances">環境設定</h2>

<!-- ![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui0.png) -->

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui1.png)

- `Port`: MOTIONER Controllerからデータを受信する為のUDPソケットのポート番号です。基本的には変更する必要がありません。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/ui_skeleton0.png)

- `Orientation-Y`: スケルトンを回転させます。北と画面の正面を揃える時などに使用してください。
- `Auto Reset`: スケルトンの絶対位置が一定範囲を超えると自動的に中心に戻る閾値を設定します。`0`の場合は自動で位置がリセットされません。
- `Fix Position`: スケルトンの位置を中央に固定します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui2.png)

- `1`: レコーディングを開始します。
- `2`: レコーディングを終了します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui3.png)

- `1`: ファイルを開きます。
- `2`: 再生します。
- `3`: 一時停止します。
- `4`: 停止します。
- `5`: ループ再生を切り替えます。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui4.png)

- `1`: 3D表示の切り替え。3D表示をオフにする事によってGPUのリソースを節約する事が出来ます。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/simple0.png)

- `2`: 環境設定を保存します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/ui_option0.png)

- `Lowpass`: スケルトンにローパスフィルターを適用します。
- `Move Lights`: ライトが自動で動きます。スケルトンの形態の把握のために使用します。


[トップに戻る](#index)

<h2 id="Skeleton-settings">スケルトン設定</h2>

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/inspector0.png)

###スケルトンの選択方法###

- 画面上のスケルトンをマウスでクリックします。選択対象のスケルトンは青枠で表示されます。選択されたスケルトンは名前が赤色で表示されます。それ以外のスケルトンの名前は黒で表示されます。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/select_skeleton0.png)


### 関節(ジョイント)の選択方法###

- 画面内のスケルトン上の関節をクリックします。選択対象の関節には赤枠が表示されます。選択された関節は赤く点滅します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/edit0.png)

###基本設定###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/inspector0.png)

- `Enter Name`: スケルトン(アクター)の名前です。任意の値を入力してください。
- `Calibration`: キャリブレーションを実行します。 **まっすぐ北を向き、両手を降ろして直立した姿勢** の状態で実行する必要があります。
- Left button: スケルトンの設定を読み込みます。
-  Middle button: スケルトンの設定を保存します。
-  Middle button: スケルトンの設定を別名で保存します。
- `OSC Out`: 選択中のスケルトンのOSC送信のオンオフを切り替えます。

####スケルトンの設定保存####
1. 左のアイコン:既存のスケルトンの設定を読み込みます。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/load_xml1.png)

2. 中央のアイコン:スケルトンの現在の設定を開かれているファイルに上書きします。

3. 右のアイコン:スケルトンの現在の設定を新規ファイルに書き出します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/save_xml0.png)

新しくスケルトンのデータを受け取った際は`xml/skeleton/default.xml`で初期化されます。
既に個別の設定ファイルがある場合はそのファイルを開き、まだ無い場合はスケルトン（スーツ着用者）の名前、表示色、スーツ着用者の関節の長さ、使用しないジョイントなどを設定し、新規ファイルとして保存してください。
また、**キャリブレーションデータも保存される**ため、一度設定を保存すれば再度スーツを着用するまではその設定ファイルを開き直すことで再度キャリブレーションを行う必要はありません。


###関節設定####
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui6.png)

1. ジョイントを選択します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/edit0.png)

2. 骨の長さを入力します。スーツの装着者の身体を計測して正しい値を入力してください。単位はセンチメートルです。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/edit1.png)

- `Enable Joint`: オフにすると選択したジョイントを使用（キャプチャ）しないようにします。使わないMotionerIMUがある場合はこちらのスイッチをオフにしてください。（例:手首、足首の動きはキャプチャする必要がないのでMotionerIMUを装着していない等。）

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/joint_error1.png)


###絶対位置設定###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui7.png)

- `Rest`: 上部スライダーで設定した位置にスケルトンを移動します。スケルトンの位置が画面から見えない場所になってしまった場合等に利用してください。

###色の設定###

スケルトンの表示色を変更出来ます。複数のスケルトンが表示されている時に各スケルトンの識別を容易にするためなどに利用してください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/color0.png)

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/color1.png)


###その他の設定###
![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/gui8.png)

- `Delete`: 選択中のスケルトンを削除します。設定ファイルも破棄されるので、必要な場合は先に保存してください。レコーディングデータのスケルトンも削除できます。

[トップに戻る](#index)

###各種エラー###

####関節（ジョイント）のエラー####

スケルトンの設定で有効になっている関節がMotionerIMUのデータを受け取っていない場合、赤く点滅します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/joint_error0.png)

MotionerIMUが正しく接続されているか、IMU、ケーブル等の物理的破損がないか、MotionerIMUに書き込まれているNode IDが正しいか等を選択してください。Motioner IMUを装着していない不要な関節な場合はその関節を選択して`Enable Joint`をオフにしてください。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/joint_error1.png)


####MOTIONERスーツのエラー####

スーツと正しく接続されていない場合、すべての関節が赤く点滅します。

![img](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Use-MOTIONER/skeleton_error0.png)

バッテリーが切れていないか、MOTIONER Controllerが破損していないか等を確認してください。

[トップに戻る](#index)

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
