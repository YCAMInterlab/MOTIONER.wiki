<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|------------|------------|------------|------------|------------|------------|------------|------------|------------|------------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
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
|MOTIONERIMUが光ってはいるが一部のパーツ（腕、足など)のデータがアプリケーションに読み込まれない|MOTIONER IMUの起動時リセットの失敗|MOTIONER controllerの電源の入り切り|該当するMOTIONER IMUとMOTIONER controllerが繋がる部分のケーブルの抜き差し|
|アプリケーション画面でボーンの動きが途切れ途切れになる|バッテリー切れ|バッテリーの交換|-|
|アプリケーション画面で一部のパーツが勝手に高速で動いている|いずれかのMOTIONER IMUの設定ノード番号が被っている|・MOTIONER IMUのノード番号確認(Arduinoのシリアルモニタ)<br>・MOTIONER IMUへのノード番号 書込み直し|該当するMOTIONER IMUの交換|
|電源を何度入れ直しても特定のパーツが動かない|・バッテリーの接触が悪い<br>・MOTIONER IMUの故障|バッテリーの交換|該当するMOTIONER IMUの交換|
|動いてないのに一部のパーツがゆっくり回転する|・fix positionにチェックが入ってる<br>・MOTIONER IMUの故障|fix positionのチェックを外す|該当するMOTIONER IMUの交換|
|動いていないのに特定のパーツが勝手に動く|・ケーブルがMOTIONER IMUから抜けかけている<br>・該当するMOTIONER IMUの故障|ケーブルの交換|該当するMOTIONER IMUの交換|
|動きがねじれている|・キャリブレーションした場所の地場が悪く方位センサが正しく働いていない<br>・ケーブルが「背中のMOTIONER IMU」から抜けかけている<br>・「背中のMOTIONERIMU」が故障している|場所を変えてキャリブレーションを行う|・「背中のMOTIONER IMU」の確認<br>・ケーブルの交換|
|ボーンが前屈できない|・腰、背中、胸のいずれかのMOTIONERIMUのケーブルが抜けかけている<br>・腰、背中、胸のいずれかのMOTIONERIMUが不調|該当のMOTIONERIMUをチェック（ケーブルの抜けかけなど）|該当するMOTIONER IMUを交換|


### General MOTIONER Use
|Error Message                    |Possible Reasons                |Solution 1                     |
|----------------------------|-----------------------------|---------------------------------|
|Cannot record motion data|If you are trying to record data, make sure there is a folder called "motion" in your data folder|Create a "motion" folder in your data folder|
|The motioner display is alternating between two actors' motion data|There are duplicate actor names|Change one of the names so that all actor's have unique IDs|

--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

