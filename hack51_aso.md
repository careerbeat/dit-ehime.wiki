xxxxxxxxxxxxxxxオリジナルここからxxxxxxxxxxxxxxx

# HACK#51 NetFilterによるMACフィルタリング
## 概要

- iptablesコマンドでMACアドレスによるフィルタリングを行う

xxxxxxxxxxxxxxxオリジナルここまでxxxxxxxxxxxxxxx

## 背景
#### MACアドレスとは
- MACアドレスは様々なネットワークデバイスに対して、製造時にあらかじめ割り当てられた48bitのアドレスで、ユニークであることが保障されているので、理論的にはアドレスの重複はない
- 48bitの数字を8bitずつ(オクテット)で区切り、16進数を用いて表現する<br>
→ 32:4D:1F:A8:B6:05

MACアドレスによるフィルタリングでは、あらかじめ登録したMACアドレスを持つコンピュータのみ接続を許可し、それ以外は拒否する

## 前提知識

[書式]

	iptables [-t テーブル] コマンド [マッチ] [ターゲット/ジャンプ]

#### テーブル

iptablesのテーブルは以下の3種類が存在する

|テーブル|詳細|
|:--|:--|
|filter|パケットフィルタリングを参照するテーブルを指定|
|nat|新しいセッションを開くパケットが参照するテーブルを指定|
|mangle|特別なパケットが参照するテーブルを指定|

#### チェイン

iptablesでは特定条件にあてはまるパケットに対しての処理ルールを定義する<br>
この条件のグループをチェインと呼び、各テーブルに記述してパケット制御を行う

|チェイン|詳細|テーブル|
|:--|:--|:--|
|INPUT|入力(受信)パケット|filter, mangle|
|OUTPUT|出力(送信)パケット|filter, nat, mangle|
|FORWARD|フォワード(転送)するパケット|filter|
|PREROUTING|受信時に宛先アドレスを変換するチェイン|nat, mangle|
|POSTROUTING|送信時に送信元アドレスを変換するチェイン|nat|

#### ターゲット

-j パラメータではターゲットを指定する必要がある<br>
パケットがマッチした際の動作を決定するものである

|ターゲット|詳細|
|:--|:--|
|ACCEPT|パケットの通過を許可|
|DROP|パケットを破棄|
|REJECT|パケットを拒否し、ICMPメッセージを返信|
|REDIRECT|特定ポートにリダイレクト|
|LOC|ログを記録|

#### コマンド

iptablesコマンドで設定していく<br>
主なコマンドとしては以下のものがある

|コマンド|詳細|
|:--|:--|
|-A(--append)|最後尾に追加|
|-D(--delete)|既存のルールの削除|
|-P(--policy)|policyの設定(デフォルトはACCEPT)|
|-L(--list)|iptablesの設定内容を表示|
|-F(--flush)|iptablesの設定を初期化(policyは初期化されない)|

## 実践

#### MACアドレスの確認方法

自身のMACアドレスを調べるには、ifconfigコマンドで確認することができる

	[root@dojo0 ~]# ifconfig eth0
	eth0      Link encap:Ethernet  HWaddr **:**:**:**:**:00  
	          inet addr:***.***.***.100  Bcast:***.***.***.***  Mask:***.***.***.***
	          (略)

遠隔地にあるマシンのMACアドレスを調べるには、pingとarpコマンドを活用すれば確認することができる

	[root@dojo0 ~]# ping -c 1 ***.***.***.101
	PING ***.***.***.101 (***.***.***.101) 56(84) bytes of data.
	64 bytes from ***.***.***.101: icmp_seq=1 ttl=64 time=0.971 ms

	--- ***.***.***.101 ping statistics ---
	1 packets transmitted, 1 received, 0% packet loss, time 2ms
	rtt min/avg/max/mdev = 0.971/0.971/0.971/0.000 ms
	[root@dojo0 ~]# /sbin/arp ***.***.***.101 | awk '{print $3}'
	HWaddress
	**:**:**:**:**:01

以下のようなシェルスクリプトを使用しても確認することができる

	[root@dojo0 ~]# cat findMAC.sh 
	#!/bin/sh
	ping -W 1 -c 1 $1 > /dev/null && /sbin/arp -n $1 | awk '{print $3}'
	[root@dojo0 ~]# ./findMAC.sh ***.***.***.101
	HWaddress
	**:**:**:**:**:01

#### 実装環境

以下のような環境で実装したとする

|ホスト名|NIC|IPアドレス|MACアドレス|
|:---|:---|:---|:--|
|dojo0|eth0|\*\*\*.\*\*\*.\*\*\*.100|\*\*:\*\*:\*\*:\*\*:\*\*:00|
|dojo1|eth0|\*\*\*.\*\*\*.\*\*\*.101|\*\*:\*\*:\*\*:\*\*:\*\*:01|


#### 準備

まずはiptablesの設定を初期化し、何も設定されてないことを確認しておく

	[root@dojo0 ~]# iptables -F
	[root@dojo0 ~]# iptables -L
	Chain INPUT (policy ACCEPT)
	target     prot opt source               destination         

	Chain FORWARD (policy ACCEPT)
	target     prot opt source               destination         

	Chain OUTPUT (policy ACCEPT)
	target     prot opt source               destination   

#### 特定のMACアドレスのみアクセスを拒否する

指定したAMCアドレスのみ拒否する設定の追加をし、iptablesの内容を確認する

	[root@dojo0 ~]# iptables -A INPUT -m mac --mac-source **:**:**:**:**:01 -j DROP 
	[root@dojo0 ~]# iptables -L
	Chain INPUT (policy ACCEPT)
	target     prot opt source               destination         
	DROP       all  --  anywhere             anywhere            MAC **:**:**:**:**:01 

	Chain FORWARD (policy ACCEPT)
	target     prot opt source               destination         

	Chain OUTPUT (policy ACCEPT)
	target     prot opt source               destination 

指定したMACアドレス側からアクセスできないことの確認をする

	[root@dojo1 ~]# ifconfig eth0
	eth0      Link encap:Ethernet  HWaddr **:**:**:**:**:01  
	          inet addr:***.***.***.101
	          (略)

	[root@dojo1 ~]# ping ***.***.***.100
	PING ***.***.***.100 (***:***:***:100) 56(84) bytes of data.
	^C
	--- ***.***.***.100 ping statistics ---
	11 packets transmitted, 0 received, 100% packet loss, time 10978ms

#### 特定のMACアドレスのみアクセス許可する

iptablesを初期化とpolicyの設定を変更した後、アクセス許可の設定を追加する

	[root@dojo0 ~]# iptables -F
	[root@dojo0 ~]# iptables -P INPUT DROP
	[root@dojo0 ~]# iptables -A INPUT -m mac --mac-source **:**:**:**:**:01 -j ACCEPT
	[root@dojo0 ~]# iptables -L
	Chain INPUT (policy DROP)
	target     prot opt source               destination         
	ACCEPT     all  --  anywhere             anywhere            MAC **:**:**:**:**:01 

	Chain FORWARD (policy ACCEPT)
	target     prot opt source               destination         

	Chain OUTPUT (policy ACCEPT)
	target     prot opt source               destination  

指定したMACアドレス側からアクセスできることの確認をする

	[root@dojo1 ~]# ping ***.***.***.100
	PING ***.***.***.100 (***.***.***.100) 56(84) bytes of data.
	64 bytes from ***.***.***.100: icmp_seq=1 ttl=64 time=1.36 ms
	64 bytes from ***.***.***.100: icmp_seq=2 ttl=64 time=0.557 ms
	64 bytes from ***.***.***.100: icmp_seq=3 ttl=64 time=1.09 ms
	^C
	--- ***.***.***.100 ping statistics ---
	3 packets transmitted, 3 received, 0% packet loss, time 2289ms
	rtt min/avg/max/mdev = 0.557/1.004/1.365/0.337 ms