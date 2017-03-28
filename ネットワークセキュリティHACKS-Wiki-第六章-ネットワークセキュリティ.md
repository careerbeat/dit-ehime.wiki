[HACK#59 ARPスプーフィングの検出](https://github.com/careerbeat/dit-ehime/wiki/%E7%AC%AC%E5%85%AD%E7%AB%A0-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3#hack59-arp%E3%82%B9%E3%83%97%E3%83%BC%E3%83%95%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AE%E6%A4%9C%E5%87%BA)

[HACK#60 スタティックARPテーブルの活用](https://github.com/careerbeat/dit-ehime/wiki/%E7%AC%AC%E5%85%AD%E7%AB%A0-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3#hack60-%E3%82%B9%E3%82%BF%E3%83%86%E3%82%A3%E3%83%83%E3%82%AFarp%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%81%AE%E6%B4%BB%E7%94%A8)

[HACK#61 SSHでの総当たり攻撃からサーバを守る](https://github.com/careerbeat/dit-ehime/wiki/%E7%AC%AC%E5%85%AD%E7%AB%A0-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3#hack61-ssh%E3%81%A7%E3%81%AE%E7%B7%8F%E5%BD%93%E3%81%9F%E3%82%8A%E6%94%BB%E6%92%83%E3%81%8B%E3%82%89%E3%82%B5%E3%83%BC%E3%83%90%E3%82%92%E5%AE%88%E3%82%8B)

[HACK#62 ネットワークの状況把握](https://github.com/careerbeat/dit-ehime/wiki/%E7%AC%AC%E5%85%AD%E7%AB%A0-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3#hack62-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E7%8A%B6%E6%B3%81%E6%8A%8A%E6%8F%A1)

[HACK#63 脆弱性のスキャン](https://github.com/careerbeat/dit-ehime/wiki/%E7%AC%AC%E5%85%AD%E7%AB%A0-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3#hack63-%E8%84%86%E5%BC%B1%E6%80%A7%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%A3%E3%83%B3)

[HACK#64 時刻同期の確保](https://github.com/careerbeat/dit-ehime/wiki/%E7%AC%AC%E5%85%AD%E7%AB%A0-%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3#hack64-%E6%99%82%E5%88%BB%E5%90%8C%E6%9C%9F%E3%81%AE%E7%A2%BA%E4%BF%9D)

# HACK#59 ARPスプーフィングの検出
## 概要
- Arpwatchを用いてMAC/IPアドレスペアが変わるなどの異常な振る舞いを検知する

### ARPとは
- IPアドレスからイーサネットのMACアドレスの情報を得られるプロトコル

LAN上のコンピュータ間で通信を行うためにはMACアドレスが必要<br>
→ ARPは既知のIPアドレスもとにMACアドレスを問い合わせ(ARPリクエスト)、該当コンピュータからMACアドレスを受け取る(ARPリプライ)<br>
→ IPアドレスとMACアドレスのペアはARPテーブルに記録され、これをもとに通信を行う

### ARPスプーフィングとは
ARPリクエストとAPRリプライはその対応を考慮して処理されていない<br>
→ 偽のARPリプライも受け取ってしまう<br>
→ 悪意あるユーザーから大量にARPリプライが送られてくると、常に偽のMACアドレスがARPテーブルに記録されてしまう
→ 正規のコンピュータと通信ができない

## 実践
Arpwatchは、プロミスキャスモードでネットワークを一定期間監視してMAC/IPアドレスペアを記録することで、記録したペアと差異が出た場合にsyslogにアラートを出す

※プロミスキャスモード：ネットワークカード(NIC)の動作モードの1つで、同一ネットワーク内を流れるすべてのパケットを受信して読み込む

下記でArpwatchをインストールしてMAC/IPアドレスペアを監視する方法を解説する

### 確認方法
1. まず、Arpwatchをインストールします

 <pre>
 yum -y install arpwatch
 </pre>

1. インストールが完了したら、arpwatchを起動します

 <pre>
 /etc/init.d/arpwatch start
 
 [自動起動したい場合]
 chkconfig arpwatch on
 </pre>

以上によりLAN上を飛び交うARPパケットの情報を収集することができます

では、下記コマンドを実行してArpwatchのログを見てみましょう
実行結果にある「new station」がマシンを検知した時のログです

<pre>
# grep arpwatch /var/log/messages (RedHat系の場合)
Feb 16 21:22:01 dojo yum[3296]: Installed: 14:arpwatch-2.1a15-16.el6.x86_64
Feb 16 21:23:17 dojo arpwatch: listening on eth0
Feb 16 21:23:23 dojo arpwatch: new station 192.168.1.125 8:0:27:e8:b8:e7
Feb 16 21:23:23 dojo arpwatch: new station 192.168.1.1 0:1e:31:75:32:6
Feb 16 21:31:52 dojo arpwatch: new station 192.168.1.63 bc:ee:7b:77:5f:1d
Feb 16 21:32:29 dojo arpwatch: new station 192.168.1.30 bc:ee:7b:77:66:f3
Feb 16 21:33:47 dojo arpwatch: new station 192.168.1.115 bc:ee:7b:77:5f:51
</pre>

また、「new station」が検知された場合は、下記の内容のメールが届くので、「mail」コマンドで閲覧できます

<pre>
# mail
From: arpwatch
To: root
Subject: new station (ホスト名) I/F名
  hostname: ホスト名
ip address: IPアドレス
 interface: I/F名
ethernet address: MACアドレス
ethernet vendor: ↑のベンダー名
 timestamp: 日時
</pre>

この情報を元にARPスプーフィングが行われていないかを確認します

# HACK#60 スタティックARPテーブルの活用 
## 概要
- 前HACKでは、ARPスプーフィングを検出する方法を紹介したが、このHACKでは事前にMACアドレスが登録されているARPテーブル(スタティックARPテーブル)を用いてARPテーブルの汚染を防ぐ
- スタティックARPテーブルを用いることで、偽のMACアドレスになっている可能性が大幅に低くなる

## 実践
ARPテーブルにMACアドレスを手動で登録するには、下記コマンドを実行する

<pre>
arp -s IPアドレス MACアドレス
</pre>

スタティックARPテーブルにより十分なセキュリティを確保するためには、LAN上のすべてのデバイスのMACアドレスをARPテーブルに登録しておく必要があるが、上記コマンドでは非常に手間がかかる

そこで、下記に同一ネットワーク上のデバイスのMACアドレスを一括登録する方法を示す

### 確認方法
1. まず、同一ネットワーク上のデバイスのMACアドレスを一括登録するシェルスクリプトを作成します<br>
 ※テキストではperlスクリプトを用いていますが、その理解のためにはperlの理解も必要となるので、ここではシェルスクリプトを用います

 <pre>
 [s_arp.sh]
 #!/bin/bash

 nmap -sP $1 | tee host-list.txt
 loopCount=$(grep -c 'MAC Address:' host- list.txt)
 TEXT=$(grep 'Nmap scan report for' host-list.txt | cut -d ' ' -f 5)
 ipList=( `echo $TEXT | tr -s ',' '\n'`)
 TEXT=$(grep 'MAC Address:' host-list.txt | cut -d ' ' -f 3)
 macList=( `echo $TEXT | tr -s ',' '\n'`)
 rm -f arpList
 touch arpList
 for i in `seq ${loopCount}`
 do
   num=`expr $i - 1`
   echo "${ipList[$num]} ${macList[$num]}" >> arpList
 done
 arp -f arpList
 </pre>
 
1. 作成したシェルスクリプトを下記のように実行します

 <pre>
 # ./s_arp.sh 192.168.1.0/24
 </pre>
 
 すると、「192.168.1.0/24」のネットワーク下のデバイス全てをARPテーブルに登録できます

最後にARPテーブルの中身を確認し、登録が行われていたら成功です

<pre>
# arp
Address                  HWtype  HWaddress           Flags Mask            Iface
192.168.11.8                     (incomplete)                              eth0
buffalo.setup            ether   74:03:bd:f9:c4:fb   CM                    eth0
192.168.11.128                   (incomplete)                              eth0
192.168.11.10            ether   2c:d0:5a:a7:74:54   CM                    eth0
192.168.11.2             ether   38:71:de:c9:b0:87   CM                    eth0
</pre>

# HACK#61 SSHでの総当たり攻撃からサーバを守る 
## 概要
- SSHでパスワード認証を行っている場合に、適切な対策を行って総当たり攻撃を防止する
 - SSHのポート変更
 - パスワード認証から鍵認証に変更する
 - SSHDに対するファイアウォールのルールを設定する<br>
※総当たり攻撃：考えられるすべてのパスワードパターンをリストアップして片っ端から検証する攻撃
- 十分強度を持ったパスワードを設定していれば問題ないが、総当たり攻撃によってさらに危険な攻撃が発生してしまうかもしれない<br>
→ そのために総当たり攻撃を防止する対策をとる

## 実践
SSHのポート変更は、標準の22番ポートではなく別のポートでリスンさせる

それにより、総当たり攻撃によりログに記録される大量のログインエラーを削減でき、重要な攻撃ログの見落としを防止できる

しかし、ポートスキャンなどの手法で変更後のポートを暴かれてしまう可能性もある

パスワード認証から鍵認証に変更すると、秘密鍵がなければSSH接続できなくなるので、不正なログインの防止に役立つ

SSHDに対するファイアウォールのルールを設定すると、鍵認証への変更より柔軟にログインユーザーを制限できる

### 確認方法
#### SSHのポート変更
/etc/ssh/sshd_configを下記のように変更して再起動します

<pre>
# vi /etc/ssh/sshd_config

[sshd_config]
Port 22000(22000番ポートに変更)

# /etc/init.d/sshd restart
</pre>

では、ポートが変更されているか確認しましょう

<pre>
# netstat -luntp
：
tcp        0      0 0.0.0.0:22000               0.0.0.0:*                   LISTEN      4843/sshd
：
tcp        0      0 :::22000                    :::*                        LISTEN      4843/sshd
：
</pre>

続いてSSH接続ができるかどうか確認しましょう

<pre>
ssh localhost (接続失敗)
ssh -p 22000 localhost (接続成功)
※ポート番号を指定しないと接続できなくなります
</pre>

#### パスワード認証から鍵認証に変更する
まず、下記コマンドで公開鍵と秘密鍵を生成しましょう

<pre>
# ssh-keygen -t rsa
[rsa]は暗号方式

Generating public/private rsa key pair. 
Enter file in which to save the key (/home/dojo/.ssh/id_rsa): (←空Enter[鍵の保存場所])
Enter passphrase (empty for no passphrase): (←パスフレーズを入力)
Enter same passphrase again: (←もう一度パスフレーズを入力)
Your identification has been saved in /home/dojo/.ssh/id_rsa. 
Your public key has been saved in /home/dojo/.ssh/id_rsa.pub.
The key fingerprint is:
8c:af:3c:25:c4:55:ea:ee:05:4e:00:b1:36:fb:ce:16 dojo@dojo.local
The key's randomart image is:
+--[ RSA 2048]----+
|    o.   ..      |
|     o  ..       |
|    +....        |
|   . oo=         |
|    ... S        |
|     .E=..       |
|      .++ .      |
|     +oo .       |
|     .=..        |
+-----------------+
</pre>

次に下記コマンドで「~/.ssh」の配下の公開鍵「id_rsa.pub」の内容を「authorized_keys」に追記しましょう

これにより、毎回パスフレーズを入力する必要がなくなります

<pre>
cat ~/.ssh/id_rsa.pub >> authorized_keys
</pre>

次に下記コマンドで「.ssh」と「authorized_keys」のパーミッションを所有者のみ読み書きできるようにします

ここでパーミッションを適切に設定していないと鍵認証に失敗します

<pre>
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
</pre>

上記コマンドを実行しても鍵認証に失敗する場合は下記コマンドも実行してホームディレクトリのパーミッションを変更しましょう

<pre>
chmod 755 ~
</pre>

最後に、パスワード認証を無効にしましょう

<pre>
# vi /etc/ssh/sshd_config
[sshd_config]
PasswordAuthentication no
</pre>

では、sshでログインしてみましょう

下記のようにパスワードを求められなかったら鍵認証の成功です

<pre>
root@localhost's password:
</pre>

#### SSHDに対するファイアウォールのルールを設定する
<b>sshdの接続元を制限する</b>

1. まず、下記コマンドで192.168.1.XXX から192.168.1.YYY へsshの応答があることを確認しましょう

 <pre>
 ssh 192.168.1.YYY
 </pre>

1. 次に、下記コマンドで192.168.1.XXXからのsshのパケットを破棄するルールを設定しましょう

 <pre>
 iptables -A INPUT -p tcp --dport 22 -s 192.168.1.XXX -j DROP
 </pre>

1. 最後に、下記コマンドで192.168.1.XXX から192.168.1.YYY へsshの応答がないことを確認しましょう

 <pre>
 ssh 192.168.1.YYY
 </pre>

<b>ログを解析してIPを制限する</b>

<b>単位時間のSYNパケットを制限する</b>

上記2つについては、難易度が高いため現在調査中です

# HACK#62 ネットワークの状況把握
## 概要
- Nmapでポートスキャンを行い、ネットワーク上のデバイスサービスを把握する
- Nmapは不正アクセスのための偵察ツールと認識されていることが多いが、ネットワーク管理には必要なツールである

## 実践
### ポートスキャンの仕組み
TCPの場合は、スリーウェイハンドシェイク(3ステップ)の機能を利用する

ステップ1:対象のサーバにSYNフラグを立てたパケット(SYNパケット)を送信<br>
※SYNパケット:TCPで接続を確立する際に、クライアントからサーバに送られるパケット

ステップ2:対象サーバーで該当のポート番号がオープン(サービスが起動)であれば、対象サーバーは「SYN+ACKパケット」を
返信<br>
※ACKパケット:接続を許可するパケット

ステップ3:対象サーバーにACKパケットを送信

UDPの場合は、UDPパケットを該当サーバーに送信した時に、
何も返信がなければサービスが起動していると判断する

サービスが停止していてポートがクローズしていると、「ICMP port unreachable」のメッセージが返信される

### 確認方法
#### TCPコネクトスキャンを行う
- 下記コマンドでTCPのコネクトスキャンを行います

 <pre>
 $ nmap {ホスト名 or IPアドレス}
 </pre>
 
- また、以下のようにIPアドレスの範囲やネットワークも指定できます

 <pre>
 $ nmap 192.168.1.1-254
 $ nmap 192.168.1.0/24
 </pre>

- 実行するとポートとその状態、サービスが分かります
- root権限で実行するとより詳細な結果が得られます

### TCPハーフスキャンを行う
- スリーウェイハンドシェイクをステップ2で終わらせます
- コンピュータのログに記録されません

 <pre>
 nmap -sS 192.168.1.XXX
 </pre>

- -Oオプションをつけると、OSの種別判定もできます

### スキャン結果をXMLフォーマットで出力する
- 下記の形式のオプションをつけるとスキャン結果をXMLフォーマットで出力できます

 <pre>
 -oX XMLファイル名
 </pre>
 
 <pre>
 nmap -sS -O -oX scandata.xml 192.168.1.XXX
 </pre>

- 出力したxmlはperlを用いることでデータベース化もできる

# HACK#63 脆弱性のスキャン 
## 概要
- Nessusを用いて、ネットワーク上のコンピュータがの各サービスが、不正アクセスを受ける可能性のあるセキュリティホールを調査する
- サービスが正常に稼働していれば問題ないと判断するのは不十分である(不正アクセスを受けたときに不具合が発生する可能性がある)

## 実践
Nessusはサービスが動作するポートを探り当て、実際のそれらに接続して既知の攻撃コード(エクスプロイトコード)で攻撃を試みる

※エクスプロイトコード:ソフトウェアの保安上の弱点(脆弱性、セキュリティホール)を利用して不正な動作が起きる様子を再現するプログラム

そして、エクスプロイトコードの有効・無効を記録しながらすべてのサービスを検査する

下記でNessusを用いたセキュリティホールの調査方法について解説する

### 確認方法
ここでは、最新バージョンのNessus 6.Xを用います

#### Nessusのインストール及び初期設定
1. まず、```http://www.tenable.com/products/nessus/select-your-operating-system```からRPMパッケージ「Nessus-6.10.1-es6.x86_64.rpm」をダウンロードしましょう

1. 下記コマンドを実行して「Nessus-6.10.1-es6.x86_64.rpm」をインストールしましょう

 <pre>
 rpm -ivh Nessus-6.10.1-es6.x86_64.rpm
 </pre>

1. ```https://www.tenable.com/products/nessus-home``` にアクセスして、無償ライセンス用のアクティベーションコードを取得しましょう

 ※アクティベーションコード:正規のライセンスの保持確認のために行われる認証処理に必要なコード
 
 1. 「Register for an Activation Code」の下部にEmailアドレスなどの必要事項を入力します

 1. 「I agree to the terms of service」にチェックを入れます

 1. 「Register」ボタンをクリックします

 1. 入力したEmailアドレスにアクティベーションコードが届きます

1. 下記コマンドを実行してNessusサービスを起動しましょう

 <pre>
 service nessusd start
 </pre>

1. ```https://localhost:8834/``` にアクセスして初期設定を行いましょう

 <pre>
 [ポイント]
 ・「Initial Account Setup」では管理画面へのログイン用アカウントを作成します
 ・「Product Registration」では取得したアクティベーションコードを入力します
 </pre>

#### Nessusを用いた脆弱性のスキャン
1. ```https://localhost:8834/``` にアクセスして管理画面にログインします

1. Nessusのスキャンのポリシーを設定します
 1. 「Policies」→「New Policy」の順でクリックします
 1. 「Basic Network Scan」をクリックします(ここでは、例として「Basic Network Scan」を選択しています)
 1. 「Name」を入力して「Save」をクリックします


1. Nessusで脆弱性スキャンを行います
 1. 「Scans」→「New Scan」の順でクリックします
 1. 「User」→ 設定済みポリシーの順でクリックします
 1. 「Name」及び「Targets」を入力して「Launch」（Save右の▼）をクリックしてスキャンを開始します

スキャン終了後「My Scans」の中の該当スキャンをクリックすると結果が表示されます

# HACK#64 時刻同期の確保 
## 概要
- NTP(Network Time Protocol)を利用して、自動で時刻の同期を行う
- 複数コンピュータ間で起きた事象を調査するときに、時刻にずれがあるとログの整合性が取りづらく、解析が非表示困難になる

## 実践
NTPは0.1秒の高精度で時刻の同期を行う

NTPはLinuxやFreeBSD、OpenBSDにオプショナルパッケージとして含まれているので、CentOS6でも設定だけで利用可能である

NTPで時刻を同期するためには/etc/ntp.confで時刻情報を提供しているNTPサーバーを指定しなければならない

サーバーを指定した後は、クライアントntpdで時刻同期を行う

下記にNTPで時刻同期を行う詳細な方法を解説する

### 確認方法
1. まず、NTPの設定ファイル「ntp.conf」を編集し、NTPサーバを指定します

 <pre>
 # vi /etc/ntp.conf
 [ntp.conf]
 server ntp.nict.jp
 ※ntp.nict.jpは日本の標準時刻を提供するNTPサーバー
 </pre>

1. 起動時に自動的にntpdが立ち上がるようにして、再起動しましょう

 <pre>
 chkconfig ntpd on
 reboot
 </pre>

以上でNTPサーバの設定は完了して時刻の同期が行われるようになりました

また、ntpdはマシン固有のクロック周期に依存する時刻のずれも自動的に修正します

その設定を有効にするには「/etc/ntp.conf」に以下を追記する必要があります

 <pre>
 driftfile /etc/ntp.drift
 </pre>