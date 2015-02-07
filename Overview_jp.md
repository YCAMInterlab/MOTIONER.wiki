<!--|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|-->
<!--|---------|---------|---------|---------|---------|---------|---------|---------|---------|-->

|[概要](./Overview_jp)|[システム](System_jp)|[基板作成](./Make-MOTIONER-IMU-and-Controller_jp)|[ストラップ作成](./Make-case-and-strap_jp)|[装着](./wear-MOTIONER_jp)|[使用](./Use-MOTIONER_jp)|[購入リスト](./Parts-list_jp)|[ダウンロード](./Downloads_jp)|
|------------|------------|------------|------------|------------|------------|------------|------------|

|[トラブルシューティング](./TroubleShooting_jp)|[RAM project](http://interlab.ycam.jp/projects/ram)|
|------------|------------|

# MOTIONER
# 概要

<h2 id="Top">ローコスト、オープンソース慣性式モーションキャプチャーシステム</h2>
![](https://github.com/YCAMInterlab/MOTIONER/wiki/res/Home/MOTIONER.jpg)

MOTIONERは山口情報芸術センター(YCAM)で行われた共同研究開発プロジェクト、Reactor for Awareness in Motion(RAM)の一環として制作されたローコストの慣性式モーションキャプチャーシステムです。MOTIONERを使用する事で、身体の動きをキャプチャー／記録／再生し、そのデータをOSC(Open Sound Control)メッセージで他のアプリケーションに送信する事ができます。送信されるデータはopenFrameworksをベースとして開発されたRAM Dance Toolkitや、OSCをサポートする多くのクリエイティブコーディング環境で使用する事が可能です。MOTIONERは安藤洋子(ザ・フォーサイス・カンパニー)をはじめとするダンサーとのコラボレーションの中で開発されました。その結果、MOTIONERは軽量で、使用者のストレスが少なく、レイテンシーの少ないシステムになりました。また、慣性式システムの特徴として、衣類の内外を問わず使用する事ができます。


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


--
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">This Document</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://interlab.ycam.jp/projects/ram" property="cc:attributionName" rel="cc:attributionURL">YCAM InterLab, Yoshito Onishi</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.