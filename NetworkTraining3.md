# Network Training Part3

### トレーニング内容
下記のネットワーク構成でクライアントからWebサーバへNATして繋げる

### ネットワーク構成
<img src="https://user-images.githubusercontent.com/29361768/27116039-ae153ff0-5109-11e7-9196-ecc0c116cd66.jpg" width="700px">

|ホスト名|NIC|IPアドレス|
|:---|:---|:---|
|example2.local|eth0|192.168.1.2|
|example.local|eth1|192.168.1.1|
||eth0|192.168.0.30|
|web.local|eth0|192.168.0.45|


# 解決手順

### 0. 準備：ネットワーク構築

各ホストのIPアドレスを上記の表に合わせて設定する。  
DEVICEのethはホストごとに適切な値を設定する必要がある。  
本環境では以下のように設定した。  

|ホスト名|NIC|IPアドレス|
|:---|:---|:---|
|example2.local|eth3|192.168.1.2|
|example.local|eth5|192.168.1.1|
||eth6|192.168.0.30|
|web.local|eth4|192.168.0.45|

また、 ***Webサーバ側からクライアント側へhttp通信を行う設定*** からは以下の環境での実装であることを注意されたい。

|ホスト名|NIC|IPアドレス|
|:---|:---|:---|
|dojo.local|eth3|192.168.1.1|
|dojo.local|eth5|192.168.1.2|
||eth6|192.168.2.200|
|dojo.local|eth4|192.168.2.202|

<br>

各端末で以下の設定を行う。
##### 0.1. ホスト名の変更
<div style="background-color: lightblue">
	hostname example2.local
</div>

##### 0.2. IPAddressの変更
<div style="background-color: lightblue">
	vim /etc/sysconfig/network-scripts/ifcfg-eth3
</div>

##### 0.3. リスタートする
<div style="background-color: lightblue">
	service network restart
</div>

<img src="https://user-images.githubusercontent.com/29361768/27116275-3f5e732c-510b-11e7-9e2d-f6e6e3e783d9.PNG">

<br><br><br>

## ■クライアント側からWebサーバ側への通信を行う

### 1. NATルータの設定

##### 1.1. MASQUERADEの設定
***192.168.1.1/24*** から来たものは ***192.168.0.0/24*** 宛てにNATするように、MASQUERADEの設定を行う。
<div style="background-color: lightblue">
	iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -d 192.168.0.0/24 -j MASQUERADE
</div>

<img src="https://user-images.githubusercontent.com/29361768/27116852-6c5b10c6-510e-11e7-9ab2-cf1f86ff0e33.PNG">

設定が追記されていることが確認できる。

##### 1.2. ip_forwardの設定
NATルータはIP転送をする必要があるので、 ***ip_forward*** の設定を0から1に変更する。

<div style="background-color: lightblue">
	echo 1 > /proc/sys/net/ipv4/ip_forward
</div>

##### 1.3. クライアント側からWebサーバ側へアクセスし動作確認

●クライアント側からアクセスする
<div style="background-color: lightblue">
	wget http://192.168.0.45/index.html
</div>
<br>
<img src="https://user-images.githubusercontent.com/29361768/27117180-5d498c96-5110-11e7-9ac1-c280f6889cf4.PNG">
<br>

●Webサーバ側でアクセスログの確認をする
<div style="background-color: lightblue">
	tail -f /var/log/httpd/access_log
</div>
<br>
<img src="https://user-images.githubusercontent.com/29361768/27117181-5febeea8-5110-11e7-963f-4a52be47d872.PNG">

以上の手順により、クライアント側からWebサーバ側へのアクセスを行うことが可能となる。
<br><br><br>

## ■Webサーバ側からクライアント側へhttp通信を行う

### 1. クライアント側の設定

##### 1.1 httpdのインストール
※インストール済みの場合は省略する。

<div style="background-color: lightblue">rpm -q httpd</div>

##### 1.2 待ち受けポートを変更
今回は待ち受けポートを<font color="SandyBrown">8080</font>にする。

**/etc/httpd/conf/httpd.conf**のディレクティブ <font color="SandyBrown">Listen</font>の行を変更する。

![listen8080](https://user-images.githubusercontent.com/29361708/27112662-689e1728-50f3-11e7-832e-d3175fcc8f0b.PNG)

##### 1.3 httpdを再起動

<div style="background-color: lightblue">servive httpd restart</div>

### 2.NATルータの設定

##### 2.1 iptablesの設定

<div style="background-color: lightblue">iptables -t nat -A POSTROUTING -s 0.0.0.0/0.0.0.0 -d 192.168.1.0/24 -j MASQURADE</div><br>

<div style="background-color: lightblue">iptables -t nat -A PREROUTING -s 0.0.0.0/0.0.0.0 ^d 192.168.1.0/24 - p tcp --dport 80 -j DNAT -to 192.168.1.1:8080</div>

##### 2.2 iptablesの内容を確認

![dnat](https://user-images.githubusercontent.com/29361708/27113145-2be47842-50f6-11e7-9eb4-f38590a4208f.PNG)

### 3.Webサーバの設定

##### 3.1 ルーティングテーブルに経路を追加

<div style="background-color: lightblue">route add default gw 192.168.2.200</div>

##### 3.2 ルーティングテーブルの内容を確認

![route_vm03](https://user-images.githubusercontent.com/29361708/27113291-f0db6e62-50f6-11e7-8b94-fbc1ff7ca4c7.PNG)

### 4.http通信を行う

#### 4.1 Webサーバへアクセスする
vm03からvm01のWebサーバに80番ポートでアクセスする。
<div style="background-color: lightblue">wget http://192.168.1.1</div>

#### 4.2 アクセスログを確認する

<div style="background-color: lightblue">tail -f /etc/log/httpd/access_log</div>

接続に成功した場合、以下のようなログが出力される。

![access_log](https://user-images.githubusercontent.com/29361708/27114930-0ff6478a-5102-11e7-84ac-c90464f3cc5c.PNG)
