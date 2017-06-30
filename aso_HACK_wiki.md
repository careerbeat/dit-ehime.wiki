# HackList
- [#6 管理者権限の分担化](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#-6-%E7%AE%A1%E7%90%86%E6%A8%A9%E9%99%90%E3%81%AE%E5%88%86%E6%8B%85%E5%8C%96)
- [#51 NetfilterによるMACフィルタリング](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#hack51-netfilter%E3%81%AB%E3%82%88%E3%82%8Bmac%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%AA%E3%83%B3%E3%82%B0)
- [#65,66 SSLによる通信の暗号化](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#66ssl%E3%81%AB%E3%82%88%E3%82%8B%E9%80%9A%E4%BF%A1%E3%81%AE%E6%9A%97%E5%8F%B7%E5%8C%96)
- [#72 Syslogサーバによるログの集中管理](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#72-syslog%E3%82%B5%E3%83%BC%E3%83%90%E3%81%AB%E3%82%88%E3%82%8B%E3%83%AD%E3%82%B0%E3%81%AE%E9%9B%86%E4%B8%AD%E7%AE%A1%E7%90%86)

---
<!-- **********************************************************-->
# \# 6 管理権限の分担化
##### ～sudoを使ってroot権限を引き渡すことなく管理作業を分担化する～
[Listにもどる](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#hacklist)

>sudoはシステムのメンテナンス作業を分業化する際に役に立つ<br>
sudoコマンドにより、root権限が必要なシステムコマンドの実行を一般のユーザに許可することが可能<br>
sudoコマンドが許可されたユーザは、rootのパスワードを知らなくてもroot権限でコマンド実行することができる<br>

>sudoコマンドの環境を設定するには、rootユーザがvisudoコマンドを実行する<br>
デフォルト設定のまま使用すると、リストに記述されたユーザすべてに無制限の権限を持たせることになる

	root ALL=(ALL) ALL
	yamada ALL=(ALL) ALL
	nabeta ALL=(ALL) ALL

>上記設定ではリストに記述されたユーザすべてがrootのパスワードを知らなくてもroot権限を持てる<br>
本当に信頼できるユーザであれば問題ないが、ユーザごとに適切に設定することで、システムコマンドへのアクセス許可を個別に行うことが可能となる

ユーザリストの書式は以下のようになる<br>

>ユーザ名 ホスト = (権限) コマンド

|パラメータ|詳細|
|:--|:--|
|ユーザ名|sudoを利用できるようにユーザ名を指定<br>グループ指定の場合は%を付ける|
|ホスト|ホストに対する許可|
|権限|suduされるユーザ名,ALLならすべてのユーザ権限|
|コマンド|利用できるコマンドの制限(ALLならすべてのコマンドを利用できる)<br>/sbin/とすれば、/sbin/以下のコマンドとなる<br>複数指定する場合はカンマで区切る|

### 実装

### 1. ユーザ追加
groupadd、useraddでグループとユーザ(パスワード)を追加する

	[root@dojo ~]# groupadd soc2
	[root@dojo ~]# useradd aso -g soc2
	[root@dojo ~]# useradd saiki -g soc2
	[root@dojo ~]# passwd aso
	[root@dojo ~]# passwd saiki

ユーザが追加できていることの確認

	[root@dojo ~]# cat /etc/passwd
	aso:x:501:501::/home/aso:/bin/bash
	saiki:x:502:501::/home/saiki:/bin/bash

### 2. visudo の設定(失敗)
visudoで各ユーザに権限を与える<br>
rootのホスト名を確認する

	[root@dojo ~]# hostname
	dojo.local

rootのホスト名はdojo.localであることが確認できたので、visudoの設定を行っていく

	[root@dojo ~]# visudo

	## Allow root to run any commands anywhere
	root    ALL=(ALL)       ALL
	aso     dojo.local=(root)        /usr/bin/sudo

設定後、asoユーザにログインし、sudoコマンドを実行してみる

	[root@dojo ~]# su - aso
	[aso@dojo ~]$ sudo visudo
	[sudo] password for aso: 
	ユーザー aso は'/usr/sbin/visudo' を root として dojo.local 上で実行することは許可されていません。すみません。

実行できない

visudoで設定変更したことの意味が分かっていなかった<br>
visudoで変更した内容は、 **sudoコマンドにより、管理者と同様の権限でコマンドを実行できる** <br>
上記の設定では、**sudoコマンドを管理者権限で実行できる**ようにする<br>なので、何がしたいか理解できないものになっている<br>

### 3. visudo の設定
visudoの記述を変更する<br>
lsコマンドを管理者権限で実行できるようにする

	[root@dojo ~]# visudo

	## Allow root to run any commands anywhere
	root    ALL=(ALL)       ALL
	aso     dojo.local=(root)       /bin/ls

>visudo編集中に、コマンドのパスを確認したいときは、コマンドモードで<br>
:! which (コマンド)<br>
と入力する

	:! which ls

	/bin/ls

	Press ENTER or type command to continue

設定保存後、asoにログインし、sudoコマンドで実行してみる<br>
また、設定したコマンド以外は実行できないことを確認する

	[root@dojo ~]# su - aso
	[aso@dojo ~]$ sudo ls -a
	.   .bash_history  .bash_profile  .emacs   .mozilla
	..  .bash_logout   .bashrc	  .gnome2

	[aso@dojo ~]$ sudo echo $0
	ユーザー aso は'/bin/echo -bash' を root として dojo.local 上で実行することは許可されていませんすみません

実行を許可できるコマンドは、カンマ区切りで複数個指定できる

	[root@dojo ~]# visudo

	## Allow root to run any commands anywhere
	root    ALL=(ALL)       ALL
	aso     dojo.local=(root)       /bin/ls,/bin/echo

	[root@dojo ~]# su - aso
	[aso@dojo ~]$ sudo echo $0
	[sudo] password for aso: 
	-bash

### エイリアスによる記述の簡略化

指定するコマンドやユーザ、コンピュータの数が多い場合はエイリアスを使用する<br>
また、**%グループ名** とすることで、ユーザの代わりにグループを指定することもできる<br>


	[root@dojo ~]# visudo

	User_Alias SOC2MEMBERS = aso, saiki
	Cmnd_Alias PROCS = /bin/kill,/bin/killall,/usr/bin/skill,/usr/bin/top

	## Allow root to run any commands anywhere
	root    ALL=(ALL)       ALL
	aso             dojo.local=(root)       /bin/ls,/bin/echo
	SOC2MEMBERS     dojo.local=(root)       /bin/mkdir
	%soc2           dojo.local=(root)       PROCS

設定後、asoが実行することのできるコマンドを確認する<br>
mkdirとtopがsudo権限で実行できていることが分かる

	[root@dojo ~]# su - aso
	[aso@dojo ~]$ sudo mkdir test
	[sudo] password for aso: 
	[aso@dojo ~]$ ll
	合計 4
	drwxr-xr-x 2 root root 4096  6月 23 15:47 2017 test
	[aso@dojo ~]$ sudo top
	[sudo] password for aso: 
	top - 15:52:12 up  4:52,  2 users,  load average: 0.36, 0.36, 0.38
	Tasks: 172 total,   1 running, 171 sleeping,   0 stopped,   0 zombie
	Cpu(s):  0.5%us,  1.1%sy,  0.5%ni, 93.6%id,  4.2%wa,  0.1%hi,  0.0%si,  0.0
	Mem:    501948k total,   494728k used,     7220k free,    21300k buffers
	Swap:  4128764k total,    59668k used,  4069096k free,   213148k cached
	
	  PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND       
	32668 root      20   0 15028 1172  832 R  2.0  0.2   0:00.01 top           
	    1 root      20   0 19344  648  424 S  0.0  0.1   0:00.66 init          
	    2 root      20   0     0    0    0 S  0.0  0.0   0:00.00 kthreadd      

同様に、saikiが実行することのできるコマンドを確認する<br>
lsは実行することができないが、mkdirとtopコマンドは実行できることがわかる

	[saiki@dojo ~]$ sudo ls
	[sudo] password for saiki: 
	ユーザー saiki は'/bin/ls' を root として dojo.local 上で実行することは許可されていません。すみません。
	[saiki@dojo ~]$ sudo mkdir test
	[sudo] password for saiki: 
	[saiki@dojo ~]$ ll
	合計 4
	drwxr-xr-x 2 root root 4096  6月 23 15:55 2017 test
	[saiki@dojo ~]$ sudo top
	[sudo] password for saiki: 
	top - 15:56:16 up  4:56,  2 users,  load average: 0.50, 0.49, 0.43
	Tasks: 172 total,   1 running, 171 sleeping,   0 stopped,   0 zombie
	Cpu(s):  0.6%us,  1.1%sy,  0.5%ni, 93.6%id,  4.2%wa,  0.1%hi,  0.0%si,  0.0
	Mem:    501948k total,   494960k used,     6988k free,    21468k buffers
	Swap:  4128764k total,    59668k used,  4069096k free,   213184k cached
	
	  PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND       
	 2541 root      20   0  184m  17m 5760 S  2.0  3.5   0:30.71 Xorg          
	    1 root      20   0 19344  648  424 S  0.0  0.1   0:00.66 init          
	    2 root      20   0     0    0    0 S  0.0  0.0   0:00.00 kthreadd      

### パスワード入力の有無

コマンド実行の際にパスワードを聞かれないように設定をする<br>
NOPASSWD:をセットしておくと、コマンドを実行する際にパスワードなしで実行できる<br>
ユーザasoがPROCSに含まれるコマンド実行時にパスワードを聞かれないことを確認する

	# visudo
	## Allow root to run any commands anywhere
	root    ALL=(ALL)       ALL
	aso             dojo.local=(root)       /bin/ls,/bin/echo
	aso             dojo.local=(root)       NOPASSWD: PROCS
	SOC2MEMBERS     dojo.local=(root)       /bin/mkdir
	%soc2           dojo.local=(root)       PROCS

	[root@dojo ~]# su - aso
	[aso@dojo ~]$ sudo ls
	[sudo] password for aso: 
	test
	[aso@dojo ~]$ sudo top
	top - 16:02:41 up  5:02,  2 users,  load average: 0.37, 0.41, 0.40
	Tasks: 173 total,   1 running, 172 sleeping,   0 stopped,   0 zombie
	Cpu(s):  0.6%us,  1.1%sy,  0.4%ni, 93.7%id,  4.1%wa,  0.1%hi,  0.0%si,  0.0
	Mem:    501948k total,   495844k used,     6104k free,    21612k buffers
	Swap:  4128764k total,    59668k used,  4069096k free,   213196k cached

	  PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND       
	    1 root      20   0 19344  648  424 S  0.0  0.1   0:00.66 init          
	    2 root      20   0     0    0    0 S  0.0  0.0   0:00.00 kthreadd      

>sudoコマンドを使用すると、一定期間の間パスワードの再入力が不要になるため、上記の確認が難しい<br>
visudo内に次のように記述することで、毎回パスワードの入力を求められる<br>

>>Defaults timestamp_timeout = 0

>設定時間は"分"単位である<br>
負の値を設定するとパスワードを要求されなくなる

### 注意点

sudoコマンドは管理者権限で実行するものであるため、root ALL=(ALL) ALL が確実に設定してあることを確認する<br>
<!-- **********************************************************-->
# HACK#51 NetfilterによるMACフィルタリング
##### ～ホワイトリストに登録していないMACアドレスを持つマシンを遮断する～
[Listにもどる](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#hacklist)

## 概要
- MACアドレスによりアクセスできるマシンのフィルタリングを行う

## 背景
### MACアドレスとは
- MACアドレスは様々なネットワークデバイスに対して、製造時にあらかじめ割り当てられた48bitのアドレスで、ユニークであることが保障されているので、理論的にはアドレスの重複はない
- 48bitの数字を8bitずつ(オクテット)で区切り、16進数を用いて表現する<br>
→ 32:4D:1F:A8:B6:05

MACアドレスによるフィルタリングでは、あらかじめ登録したMACアドレスを持つコンピュータのみ接続を許可し、それ以外は拒否する

## 前提知識

[書式]

	iptables [-t テーブル] コマンド [マッチ] [ターゲット/ジャンプ]

### テーブル

iptablesのテーブルは以下の3種類が存在する

|テーブル|詳細|
|:--|:--|
|filter|パケットフィルタリングを参照するテーブルを指定|
|nat|新しいセッションを開くパケットが参照するテーブルを指定|
|mangle|特別なパケットが参照するテーブルを指定|

### チェイン

iptablesでは特定条件にあてはまるパケットに対しての処理ルールを定義する<br>
この条件のグループをチェインと呼び、各テーブルに記述してパケット制御を行う

|チェイン|詳細|テーブル|
|:--|:--|:--|
|INPUT|入力(受信)パケット|filter, mangle|
|OUTPUT|出力(送信)パケット|filter, nat, mangle|
|FORWARD|フォワード(転送)するパケット|filter|
|PREROUTING|受信時に宛先アドレスを変換するチェイン|nat, mangle|
|POSTROUTING|送信時に送信元アドレスを変換するチェイン|nat|

### ターゲット

-j パラメータではターゲットを指定する必要がある<br>
パケットがマッチした際の動作を決定するものである

|ターゲット|詳細|
|:--|:--|
|ACCEPT|パケットの通過を許可|
|DROP|パケットを破棄|
|REJECT|パケットを拒否し、ICMPメッセージを返信|
|REDIRECT|特定ポートにリダイレクト|
|LOC|ログを記録|

### コマンド

iptablesコマンドで設定していく<br>
主なコマンドとしては以下のものがある

|コマンド|詳細|
|:--|:--|
|-A(--append)|最後尾に追加|
|-D(--delete)|既存のルールの削除|
|-P(--policy)|policyの設定(デフォルトはACCEPT)|
|-L(--list)|iptablesの設定内容を表示|
|-F(--flush)|iptablesの設定を初期化(policyは初期化されない)|

## 確認方法

### 実装環境

|ホスト名|NIC|IPアドレス|MACアドレス|
|:---|:---|:---|:--|
|dojo0|eth0|\*\*\*.\*\*\*.\*\*\*.100|\*\*:\*\*:\*\*:\*\*:\*\*:00|
|dojo1|eth0|\*\*\*.\*\*\*.\*\*\*.101|\*\*:\*\*:\*\*:\*\*:\*\*:01|



まずはiptablesの設定を初期化し、何も設定されてないことを確認しておく

	[root@dojo0 ~]# iptables -F
	[root@dojo0 ~]# iptables -L
	Chain INPUT (policy ACCEPT)
	target     prot opt source               destination         

	Chain FORWARD (policy ACCEPT)
	target     prot opt source               destination         

	Chain OUTPUT (policy ACCEPT)
	target     prot opt source               destination   

### 特定のMACアドレスのみアクセスを拒否する

指定したAMCアドレスのみ拒否する設定を行う<br>
設定の追加をし、iptablesの内容を確認する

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

### 特定のMACアドレスのみアクセス許可する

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


### MACアドレスの確認方法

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

### 参考
・[macアドレスによるフィルタリング](http://www.ksknet.net/cat13/mac.html)
・[CentOS iptablesによるパケットフィルタ](http://www.unix-power.net/linux/iptables.html)
・[OXY NOTES コピペから脱出！iptablesの仕組みを理解して環境に合わせた設定をしよう](http://oxynotes.com/?p=6361)

<!-- **********************************************************-->
# \#66 SSLによる通信の暗号化

セキュアな通信を確保するために、SSLによる通信の暗号化を行う<br>

### 1. opensslのインストール

	[root@dojo ~]# yum -y install openssl

### 2. 認証局(CA)の作成

自身で認証局(CA)を構築する

	[root@dojo ~]# /etc/pki/tls/misc/CA -newca
	CA certificate filename (or enter to create)

	Making CA certificate ...
	Generating a 2048 bit RSA private key
	・・・
	(略)
	・・・
	Write out database with 1 new entries
	Data Base Updated

途中入力項目がいくつかあるので、適切な値を入力する<br>
以下に今回入力したデータを記載する

|入力項目|意味|入力内容|
|:--|:--|:--|
|CA certificate filename(or enter to create)|CAファイルを置く場所|Enter|
|Enter PEM pass phrase:|CAの秘密鍵パスワード|パスワード|
|Verifying - Enter PEM pass phrase:|CAの秘密鍵パスワードの確認|パスワード|
|Country Name(2 letter code)[XX]:|国名|JP|
|State or Province Name (full name)[]:|都道府県|Ehime|
|Locality Name (eg, city) [Default City]:|市区町村名|Matsuyama|
|Organization Name (eg, company)<br>[Default Company Ltd]:|組織名|Aso.alpha.jp|
|Organizational Unit Name (eg, section) []:|担当部署名|AsoSystem|
|Common Name <br>(eg, your name or your server's hostname) []:|ホスト名|x.x.x.41|
|	Email Address []:|メールアドレス|Enter|
|A challenge password []:|証明書を破棄する際に必要となるパスワード|Enter|
|An optional company name []:|組織名の略称|Enter|
|Enter pass phrase for <br>/etc/pki/CA/private/./cakey.pem:|CAの秘密鍵のパスワード|パスワード|

作成されたCA証明書は以下の場所に保存されている

|名称|場所|
|:--|:--|
|公開鍵|/etc/pki/CA/private/cacert.pem|
|CA秘密鍵|/etc/pki/CA/private/cakey.pem|

### 3.サーバ証明書の秘密鍵作成

秘密鍵を保存するためのディレクトリを作成し、そこで鍵生成を行う

	[root@dojo ~]# mkdir /etc/pki/ssl
	[root@dojo ~]# cd /etc/pki/ssl

	[root@dojo ssl]# openssl genrsa -out server.key -aes256 2048
	Generating RSA private key, 2048 bit long modulus
	...................................+++
	...................................................................+++
	e is 65537 (0x10001)
	Enter pass phrase for server.key:
	Verifying - Enter pass phrase for server.key:

|入力項目|意味|入力内容|
|:--|:--|:--|
|Enter pass phrase for server.key:|秘密鍵のパスワード|パスワード|
|Verifying - Enter pass phrase for server.key:|パスワードの確認|パスワード|

以上の設定で、認証局を構築することができた<br>

### 4. サーバ証明書作成

サービスで実際に使用する鍵を生成する

	[root@dojo ssl]# openssl req -new -key server.key -out server.csr
	Enter pass phrase for server.key:
	You are about to be asked to enter information that will be incorporated
	into your certificate request.
	What you are about to enter is what is called a Distinguished Name or a DN.
	(略)
	・・・

|入力項目|意味|入力内容|
|:--|:--|:--|
|Enter pass phrase for server.key:|サーバー秘密鍵のパスワード|パスワード|
|Country Name (2 letter code) [XX]:|国名|JP|
|State or Province Name (full name) []:|都道府県名|Ehime|
|Locality Name (eg, city) [Default City]:|市区町村名|Matsuyama|
|Organization Name<br> (eg, company) [Default Company Ltd]:|組織名|Asoalpha.jp|
|Organizational Unit Name (eg, section) []:|担当部署名|AsoSystem|
|Common Name<br> (eg, your name or your server's hostname) []:|ホスト名|x.x.x.41|
|Email Address []:|メールアドレス|Enter|
|A challenge password []:|証明書を破棄する際に必要となるパスワード|Enter|
|An optional company name []:|組織名の略称|Enter|


### 5. サーバ証明書へのCAの署名

サーバ証明書へのCAの署名をし、、SSL証明書を作成する

	[root@dojo ssl]# openssl ca -config /etc/pki/tls/openssl.cnf -in server.csr -keyfile /etc/pki/CA/private/cakey.pem -cert /etc/pki/CA/cacert.pem -out server.crt
	Using configuration from /etc/pki/tls/openssl.cnf
	Enter pass phrase for /etc/pki/CA/private/cakey.pem:
	Check that the request matches the signature
	Signature ok
	The organizationName field needed to be the same in the
	CA certificate (Aso.alpha.jp) and the request (Asoalpha.jp)

CAのOrganizationNameが違うため、SSL証明書が作成できなかった<br>
サーバ証明書を作り直す

--------------------------------
### サーバ証明書作のり直し
4.と同様の作業を行う<br>
Organization Nameを統一させるため、Aso.alpha.jpとして作成する

	[root@dojo ssl]# openssl req -new -key server.key -out server.csr
	Enter pass phrase for server.key:
	You are about to be asked to enter information that will be incorporated
	・・・
	(略)
	・・・
	Organization Name (eg, company) [Default Company Ltd]:Aso.alpha.jp
	(略)




再度、署名をする

	[root@dojo ssl]# openssl ca -config /etc/pki/tls/openssl.cnf -in server.csr -keyfile /etc/pki/CA/private/cakey.pem -cert /etc/pki/CA/cacert.pem -out server.crt
	Using configuration from /etc/pki/tls/openssl.cnf
	Enter pass phrase for /etc/pki/CA/private/cakey.pem:
	Check that the request matches the signature
	Signature ok
	・・・
	(略)
	・・・
	Sign the certificate? [y/n]:y
	failed to update database
	TXT_DB error number 2

エラーが出たので　証明書の要求をrevokeする

	[root@dojo ssl]# openssl ca -revoke /etc/pki/CA/newcerts/A48A38AD79BA87F1.pem
	Using configuration from /etc/pki/tls/openssl.cnf
	Enter pass phrase for /etc/pki/CA/private/cakey.pem:
	Revoking Certificate A48A38AD79BA87F1.
	Data Base Updated

再々度、署名をする

	[root@dojo ssl]# openssl ca -config /etc/pki/tls/openssl.cnf -in server.csr -keyfile /etc/pki/CA/private/cakey.pem -cert /etc/pki/CA/cacert.pem -out server.crt
	Using configuration from /etc/pki/tls/openssl.cnf
	Enter pass phrase for /etc/pki/CA/private/cakey.pem:
	Check that the request matches the signature
	Signature ok
	・・・
	(略)
	・・・
	Certificate is to be certified until Jun 25 02:05:46 2027 GMT (3650 days)
	Sign the certificate? [y/n]:y
	1 out of 1 certificate requests certified, commit? [y/n]y
	Write out database with 1 new entries
	Data Base Updated

問題なく署名できたので、作業を進める

--------------------------------

最後に、それぞれの鍵が生成できているのか確認をする

秘密鍵の確認

	[root@dojo ssl]# openssl rsa -in server.key -text

CSR(署名要求書)の確認

	[root@dojo ssl]# openssl req -in server.csr -text

証明書の確認

	[root@dojo ssl]# openssl x509 -in server.crt -text

### 6. クライアントへの証明書の配布

ApacheをSSL対応するために必要な、mod_sslのインストールをする

	[root@dojo ssl]# yum install mod_ssl

SSL証明書の設定をする

	[root@dojo ssl]# vim /etc/httpd/conf.d/ssl.conf

	SSLCertificateFile /etc/pki/ssl/server.crt
	SSLCertificateKeyFile /etc/pki/ssl/server.key

httpdの再起動

	[root@dojo CA]# service httpd restart
	httpd を停止中:                                            [  OK  ]
	httpd を起動中: httpd: apr_sockaddr_info_get() failed for dojo.local
	・・・
	(略)
	・・・
	Enter pass phrase:
	OK: Pass Phrase Dialog successful.
	                                                           [  OK  ]

Webブラウザが受け入れることのできるSSL証明書の書式はPEMとDERの2種類であるので、DERを生成する

	[root@dojo html]# openssl x509 -in cacert.pem -inform PEM -out cacert.der -outform DER

作成したファイルをvar/www/html/へコピー

	[root@dojo ssl]# cp cacert.der /var/www/html/
	[root@dojo ssl]# cp cacert.pem /var/www/html/

PEMとDERが証明書であることを認識させるために、Apache の mime.typesの設定を変更する

	[root@dojo ssl]# vim /etc/mime.types
	AddType application/x-x509-ca-cert .der



クライアントからfirefoxで"x.x.x.41/cacert.der"へアクセスすると、信頼するかどうかの確認画面が出る<br>
認証後、https通信が行えるようになることが確認できる


##### 参考
[CentOS6.5 OpenSSLでオレオレ認証局](http://qiita.com/T_Tsan/items/632e83167bbc3a90ad4e)<br>
[$yuzu->log(); OpenSSLでオレオレSSL証明書の作成ログ](http://yuzurus.hatenablog.jp/entry/oreore-ca)

<!-- **********************************************************-->
# #72 Syslogサーバによるログの集中管理
##### ～ログをリモートサーバに保存することで攻撃者から保護する～
[Listにもどる](https://github.com/careerbeat/dit-ehime/wiki/aso_HACK_wiki#hacklist)

## 背景

攻撃者にコンピュータ内へ侵入された際の結果を知る方法として、ログを調査することが一つの手法として存在する<br>
しかし、そのログが攻撃者により改ざんされていた場合は確認することができない<br>
そこで、専用のログサーバを構築し、全てのログを集中的に管理することができればこの問題を解決することができる<br>

## 概要

- ログサーバを構築し、コンピュータの監視を行う

## 前提知識

- syslogはシステムメッセージの送受信やファイル記録を行ったりする仕組みのこと
- rsyslogとはreliable syslogのことであり、信頼性のあるログ転送を実現したものである
- CentOS6.X以降は、デフォルトでrsyslogdがインストールされている



## 実践

#### 受信側の設定
rsyslogの確認

	[root@dojo sh]# chkconfig --list rsyslog
	rsyslog        	0:off	1:off	2:on	3:on	4:on	5:on	6:off
	[root@dojo sh]# which rsyslogd
	/sbin/rsyslogd
	[root@dojo sh]# cat /etc/sysconfig/rsyslog 
	# Options for rsyslogd
	# Syslogd options are deprecated since rsyslog v3.
	# If you want to use them, switch to compatibility mode 2 by "-c 2"
	# See rsyslogd(8) for more details
	SYSLOGD_OPTIONS="-c 5"

rsyslog.conf の編集<br>
Provides TCP syslog reception下のコメントアウトを外すことで、TCP514でlistenするようになる<br>

	[root@dojo sh]# vim /etc/rsyslog.conf
	# Provides TCP syslog reception
	$ModLoad imtcp
	$InputTCPServerRun 514

	# Allow src host
	$AllowdSender TCP, ***.***.***.101

rsyslogの再起動

	[root@dojo sh]# service rsyslog restart
	システムロガーを停止中:                                    [  OK  ]
	システムロガーを起動中:                                    [  OK  ]


#### 送信側の設定

受信側同様にrsyslogの確認を行った後、rsyslog.confの編集をする<br>
@がひとつならUDPを、@がふたつならTCPによる通信を行う<br>
ポート番号を省略した場合は514が適用される

	[root@dojo sh]# vim /etc/rsyslog.conf
	*.* @@***.***.***.100:514

rsyslogの再起動

	[root@dojo sh]# service rsyslog restart
	システムロガーを停止中:                                    [  OK  ]
	システムロガーを起動中:                                    [  OK  ]

#### 確認

受信側でログファイルを確認する

	[root@dojo sh]# tail -f /var/log/messages

その間に送信側でrsyslogの再起動をする

	[root@dojo sh]# service rsyslog restart
	システムロガーを停止中:                                    [  OK  ]
	システムロガーを起動中:                                    [  OK  ]

受信側でログを確認できる

	[root@dojo sh]# tail -f /var/log/messages
	Jun 26 15:20:26 dojo kernel: Kernel logging (proc) stopped.
	Jun 26 15:20:26 dojo rsyslogd: [origin software="rsyslogd" swVersion="5.8.10" x-pid="4454" x-info="http://www.rsyslog.com"] exiting on signal 15.
	Jun 26 15:20:26 dojo kernel: imklog 5.8.10, log source = /proc/kmsg started.
	Jun 26 15:20:26 dojo rsyslogd: [origin software="rsyslogd" swVersion="5.8.10" x-pid="4524" x-info="http://www.rsyslog.com"] start

以上の設定で、ログの送受信が可能となる

### 参考
[GOISBLOG システムログ管理サーバの設定手順](https://genchan.net/it/server/3960/)<br>
[Server World リモートホストにログを転送する](https://www.server-world.info/query?os=CentOS_6&p=rsyslog)

[前ページへもどる](https://github.com/careerbeat/dit-ehime/wiki/OKR%E3%81%9F%E3%82%8D%E3%81%86)
<!-- **********************************************************-->