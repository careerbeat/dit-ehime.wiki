## トレーニングの内容
下記のネットワーク構成でHOST1からHOST3へ通信(ping)が行えるように環境を構築しよう。
<br>
<br>  
## ネットワークの構成
![](https://raw.githubusercontent.com/wiki/careerbeat/dit-ehime/images/fujinaka/20170219_01.png)

|ホスト名|NIC|IPアドレス|
|---|---|---|
|HOST1|eth0|192.168.1.100|
|HOST2|eth0|192.168.1.200|
||eth1|192.168.2.200|
|HOST1|eth0|192.168.2.100|
<br>
<br>  

## 進め方について
+ ２人１組のチームで協力して課題解決を行ってください。
<br>
<br>  

## タイムスケジュール（仮）
|時間|内容|
|---|---|---|
|09:00〜16:00|実習|
|16:00〜17:00|答え合わせ|
|18:00〜|Wikiにまとめる|

<br>

## 環境の準備（インポート）
+ \\DOJO011\share\fujinaka\Network-Training-Part1
 + HOST1.ova
 + HOST2.ova
 + HOST3.ova
<br>
<br>

## Tips
tcpdumpでicmpをフィルタして状態を表示するコマンド
+ tcpdump icmp[icmptype] == 0 or icmp[icmptype] == 8 

<br>
<br>
---
## まとめ
* [チームサブネットシスター](https://github.com/careerbeat/dit-ehime/wiki/Network-Training-Part1-チーム1)
* [チームレディーマキ](https://github.com/careerbeat/dit-ehime/wiki/%E5%8A%A0%E8%B3%80%E5%B1%B1%E3%83%BB%E7%89%A7%E3%83%81%E3%83%BC%E3%83%A0%E3%81%BE%E3%81%A8%E3%82%81)
* [FUJITASTIC](https://github.com/careerbeat/dit-ehime/wiki/(Team-B)-Network-Training-Part1-Summary-FUJITASTIC)
