## トレーニングの内容

下記のネットワーク構成でクライアントからWebサーバへNATして繋げてみよう

## ネットワークの構成
![masquerade_verification_environment2](https://cloud.githubusercontent.com/assets/25141356/23239587/7fe4eeec-f9ab-11e6-9571-7ef2f1c5d183.jpg)

|ホスト名|NIC|IPアドレス|
|---|---|---|
|example2.local|eth0|192.168.1.2|
|example.local|eth1|192.168.1.1|
||eth0|192.168.0.30|
|web.local|eth0|192.168.0.45|

## 進め方について
+ ２人１組のチームで協力して課題解決を行ってください。
+ [URL](http://www.kurobuti.com/blog/?p=5112)の内容にそって実施してください
 + NATルーターでMASQUERADE設定
 + NATの設定を確認
 + IP転送の許可
 + クライアントからWebサーバへアクセスし動作確認

## タイムスケジュール（仮）

|時間|内容|
|---|---|
|09:00〜16:00|実習|
|16:00〜17:00|答え合わせ
|18:00〜|Wikiにまとめる|

## 環境の準備（インポート）

+ \DOJO011\share\fujinaka\Network-Training-Part3
 + example2.ova
 + example.ova
 + web.ova

## まとめ
[Lady Maki's sister Team](https://github.com/careerbeat/dit-ehime/wiki/NetworkTraining-Part.3)<br>
[サイキック☆太郎](https://github.com/careerbeat/dit-ehime/wiki/NetworkTraining-Part.3)