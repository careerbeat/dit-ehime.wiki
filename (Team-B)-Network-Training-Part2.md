## トレーニングの内容
下記のネットワーク構成でvm01から存在しないIPアドレス宛てのパケットをiptablesでnatし、別のIPアドレスで受けとることができるかを検証しよう

## 学習のポイント
+ パケット内IPヘッダに送信元アドレスと宛先アドレスが記載されている
+ 送信元アドレスを変換するNATのことをSNATと呼ぶ
+ 宛先アドレスを書き換えるNATのことをDNATと呼ぶ
+ iptablesのSNATはPOSTROUTINGチェインで、DNATはPREROUTINGチェインで行う


## ネットワークの構成
![](https://raw.githubusercontent.com/wiki/careerbeat/dit-ehime/images/fujinaka/20170220_01.png)

|ホスト名|NIC|IPアドレス|
|---|---|---|
|vm01|eth0|192.168.100.1|
|vm02|eth0|192.168.100.2|
||eth1|192.168.200.2|
|vm03|eth0|192.168.200.3|

## 進め方について
+ ２人１組のチームで協力して課題解決を行ってください。
+ [URL](http://techblog.raccoon.ne.jp/archives/47152095.html)の内容にそってSTEP1～STEP3までを実施
 + STEP1 : vm01にルーティング追加
 + STEP2 : vm02にDNAT設定を追加
 + STEP3 : vm02にSNAT(NAPT)設定を追加

## タイムスケジュール（仮）

|時間|内容|
|---|---|
|09:00〜16:00|実習|
|16:00〜17:00|答え合わせ|
|18:00〜|Wikiにまとめる|

<br>

## 環境の準備（インポート）
+ \\DOJO011\share\fujinaka\Network-Training-Part2
 + vm01.ova
 + vm02.ova
 + vm03.ova

---
## まとめ
[Lady Maki's sister Team](https://github.com/careerbeat/dit-ehime/wiki/NetworkTraining-Part.2) <br>
[麻生太郎](https://github.com/careerbeat/dit-ehime/wiki/NetworkTraining2_aso) <br>
[サイキック☆YA](https://github.com/careerbeat/dit-ehime/wiki/NetworkTraining2_saiki) <br>

---
## 追加課題
![](https://raw.githubusercontent.com/wiki/careerbeat/dit-ehime/images/fujinaka/20170223_01.png)
