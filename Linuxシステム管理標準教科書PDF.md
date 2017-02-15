# 2.5 DHCPサーバの構築
### はじめに
「2.5 DHCPサーバの構築」をVertualBoxのネットワークで実施したときのメモです。


### 環境の準備
* ゲストOS-A（DHCP-SERVER）  
eth0:NAT  
eth1:内部ネットワーク  

* ゲストOS-B（DHCP-CLIENT）  
eth0:内部ネットワーク    

### ネットワークイメージ
![TEST](https://raw.githubusercontent.com/wiki/careerbeat/dit-ehime/images/fujinaka/20170213_01.png)  

### 主な作業手順　（詳しくはPDFを参照）
```
[DHCP-SERVER]
1.DHCPサーバのインストール
# yum -y install dhcp

2.DHCPサーバの設定
# vi /etc/dhcp/dhcpd.conf

3.DHCPサービスの再起動
# service dhcpd start (or restart)

[DHCP-CLIENT]
1.DHCPの有効化
# vi /etc/sysconfig/network-scripts/ifcfg-eth0
BOOTPROT=dhcp ※

2.networkサービスの再起動
# service network restart


```

# 5.2 システム管理
### はじめに
教科書の手順で「5.2.1 stressコマンドのインストール」が失敗したときのメモです。

### コマンド
```
1. stress-1.0.4.tar.gzをダウンロード
# wget http://people.seas.harvard.edu/~apw/stress/stress-1.0.4.tar.gz

2. stress-1.0.4.tar.gzを展開
# tar zxvf stress-1.0.4.tar.gz

3. カレントディレクトリをstress-1.0.4に変更
# cd stress-1.0.4

4. cofigureを実行
# ./configure

5. コンパイルする
# make

6. stressコマンドをインストール
# make install
```
