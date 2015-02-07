|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[Troubleshooting](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|------------|------------|------------|------------|------------|------------|------------|------------|


#トラブルシューティング リスト

### 電源をONにした時に発生するトラブル

|エラー内容                    |考えられる原因                 |対応１                            |対応２                            |
|----------------------------|-----------------------------|---------------------------------|---------------------------------|
|いずれかのMOTIONERIMUが光らない|・MOTIONERIMUコネクタの故障<br>・ケーブルがMOTIONERIMUから抜けかけている<br>・ケーブルがMOTIONERcontrollerから抜けかけている<br>・ケーブルの断線<br>・MOTIONERIMUの故障<br>・MOTIONERcontrollerの故障<br>|該当するMOTIONERIMUとMOTIONERcontrollerが繋がる部分のケーブルの抜き差し|該当するMOTIONER IMUの交換|
|複数のMOTIONERIMUが光らない|・ケーブルがMOTIONERcontrollerから抜けかけている<br>・MOTIONERcontrollerの故障|該当する複数のMOTIONERIMUとMOTIONERcontrollerが繋がる部分のケーブルの抜き差し|-|
|全身のMOTIONERIMUが光らない|・バッテリー切れ<br>・MOTIONERcontroller電池コネクタの損傷|バッテリーの抜き差し|バッテリーの交換|


### キャリブレーション時に発生するトラブル
|エラー内容                    |考えられる原因                 |対応１                            |対応２                            |
|----------------------------|-----------------------------|---------------------------------|---------------------------------|
|いずれかのMOTIONERIMUが光ってはいるがデータが来ない|MOTIONERIMUのリセットの失敗|コントローラーの電源の入り切り|該当MOTIONERIMUとMOTIONERcontrollerが繋がる部分のケーブルの抜き差し|
|MOTIONERIMU用アプリケーションの画面でボーンの動きが途切れ途切れになる|バッテリー切れ|バッテリーの交換|-|
|ボーンの一部が勝手にバタバタと高速で動いている|特定のMOTIONERIMUの設定ノード番号が被っている|MOTIONERIMUのノード番号確認(Arduinoのシリアルモニタ)書込み直し|MOTIONERIMUの交換|
|電源を何度入れ直しても特定のノードが動かない|バッテリーの接触が悪い可能性が高い|バッテリーの交換|-|
|動いてないのにボーンの一部が回転する|・fix positionにチェックが入ってる<br>・特定のノードのMOTIONERIMUが故障している|fix positionのチェックを外す|特定のノードのMOTIONERIMUを交換する|
|動いていないのに特定のノードのみ勝手に動く|・そのノードのMOTIONERIMUに繋がるケーブルの確認<br>そのノードのセンサーの故障|特定のノードのMOTIONER IMUを交換する|-|
|動きがねじれている|・場所の地場が悪く方位センサが正しく働いていない<br>・ケーブルが背中のMOTIONERIMUから抜けかけている<br>・背中のMOTIONERIMUが故障している|場所を変えてキャリブレーションを行う|背中のMOTIONERIMUを確認する|
|ボーンが前屈できない|・腰、背中、胸のいずれかのMOTIONERIMUのケーブルが抜けかけている<br>・腰、背中、胸のいずれかのMOTIONERIMUが不調|該当のMOTIONERIMUをチェック（ケーブルの抜けかけなど）|該当のMOTIONERIMUを交換|




--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

