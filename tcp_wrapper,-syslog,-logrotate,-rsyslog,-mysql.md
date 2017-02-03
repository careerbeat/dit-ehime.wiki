# 概要
**①tcm_wrapper<br>**
**②syslog<br>**
**③rsyslog<br>**

# 始めに

eth3に繋がるように/etc/sysconfig/network-scripts/ifcfg-eth2を修正<br>
1.HWADDRの修正<br>
2.(必要があれば)DEVICEの修正
※DHPCを用いるためIPアドレスを設定する必要はありません。

## 1.Vol.013 – tcp_wrapper でログをとる

http://www.usupi.org/sysad/013.html

tcp_wrapperとは…ホストへのアクセス制御が可能になるプログラム

注意:初期状態にはtelnetコマンドが入っていません。
自分の環境で試す場合には下記を参考にしてtelnetコマンドを
使用できるよう


準備にしてください。

①TCP Wrapperの確認
ldd /usr/sbin/sshd | grep libwrap
②telnetコマンドを使用できるか確認
telnet
※telnetを中断するためには”q”キー+”Enter”を押す
③telnetの設定変更
vi /etc/xinetd.d/telnet
以下の2箇所を修正
1. server = /usr/sbin/tcpd
2. server_flags = /usr/sbin/in.telnetd
/etc/init.d/xinetd restart
④allowの設定変更
vi /etc/hosts.allow
in.telnetd : ALL : spawn (/usr/bin/logger -i -p auth.info \%d\: connected from %h) &
⑤telnetコマンドを試す
telnet localhost
⑥ログファイルの確認
grep logger /var/log/messages

小ネタ:現在はrsyslogを使用しているため、あまり意味はない

## 2.Vol.014 – tcp_wrapper でアクセス制御

http://www.usupi.org/sysad/014.html
Linuxサーバー構築標準教科書.pdf p131～p133の内容

/etc/hosts.deny と /etc/hosts.allowについて
デーモンとクライアントの組み合わせが
/etc/hosts.denyに該当→アクセスを拒否
/etc/hosts.allowに該当→アクセスを許可

①/etc/hosts.denyの設定変更
vi /etc/hosts.deny
sshd : localhost
②sshで接続
ssh dojo@localhost → 接続できないことを確認
ssh dojo@”自分のeth0のIPアドレス” → 接続できることを確認
③/etc/hosts.allow と /etc/hosts.denyの設定変更
vi /etc/hosts.allow
sshd : localhost
vi /etc/hosts.deny
sshd : ALL
④sshで接続
ssh dojo@localhost → 接続できることを確認
ssh dojo@”自分のeth0のIPアドレス” → 接続できないことを確認
⑤/etc/hosts.denyの設定変更(③の別方法)
vi /etc/hosts.deny
sshd : ALL EXCEPT localhost
⑥sshで接続
ssh dojo@localhost → 接続できることを確認
ssh dojo@”自分のeth0のIPアドレス” → 接続できないことを確認

## 3.Vol.015 – tcp_wrapper 完結編

http://www.usupi.org/sysad/015.html

tcp_wrapperの導入について
最初からがちがちに設定を行うと、今まで動いていたサービスが動かなる恐れがあるため、少しずつ制限を加えていくことを推奨
例SSHを管理者のマシンであるlocalhostしか許可しないようにするにはhosts.denyに
sshd : ALL EXCEPT localhost
と追加を行う
反対にサーバーを仕立てあげる場合はデフォルトを全部拒否にしておいて、許可したい条件のみ記述する方法が好ましい

実際の設定手順
いきなりdenyやallowに反映させることはリスクがあるそのためのコマンドが
tcpdchkとtcpdmatch

カレントディレクトリにある allowとdenyファイルの確認
①ファイルのコピー
cp /etc/hosts.allow /hosts.allow
cp /etc/hosts.deny /hosts.deny
②正常に動作するか確認
tcpdmatch -d sshd localhost
accessの項目がgrantedなら許可、deniedなら拒否

## 4.Vol.016 – syslog を管理する
## 5.Vol.017 – syslog を集中管理する

http://www.usupi.org/sysad/016.html
http://www.usupi.org/sysad/017.html

①/etc/syslog.confを確認
cat /etc/syslog.conf
②実行中のsyslogを確認
ps aux|grep syslog|grep -v grep

注意:CentOS6.0から /etc/syslog.confがなくなって/etc/rsyslog.confが代用

syslogとrsyslogについて
・共通点
どちらもUNIX系のOSにおけるシステム関連のログを記録するための仕組み
・相違点
rsyslogの方ができることが多い
データベースへのログ保存やTCP転送のログ保存といった機能の搭載
・小ネタ
「rsyslog」の頭文字「R」は「reliable(信頼できる)」という意味で、syslogより高い信頼性を実現することを目標として開発
まとめ
rsyslogはsyslogの進化版

参考:http://wa3.i-3-i.info/diff238syslog.html

## 6.Vol.018 – ログをローテーションする

http://www.usupi.org/sysad/018.html

①/etc/logrotate.confを確認する
cat /etc/logrotate.conf
weekly…周期
rotate 4 … ログの保存期間
include…指定したファイルを読込む
②ログを変えたことをsyslogdに知らせるファイルの確認
cat /etc/logrotate.d/syslog
③logrotateを実行する
logrotate /etc/logrotate.conf
※すでに実行済みなため特に意味はない

## 7.Vol.132 – ログを集計してグラフにする

http://www.usupi.org/sysad/132.html

①perlのスクリプトを記載する
vi perl.sc

②作成したスクリプトの権限を変更する
chmod 700 perl.sc
③スクリプトを実行する
./perl.sc /var/log/maillog

## 8.Vol.133 – 特定のログをメールで通知する

http://www.usupi.org/sysad/133.html
ログインに失敗したときにログの検知をしてメールで通知
/var/log/secureに書き込まれるログが対象
①パイプを作成
mkfifo -m 600 /var/log/authpriv
②rsyslogの再起動
/etc/init.d/rsyslog restart
④perlのスクリプトを記載する
vi perl2.sc

⑤作成したスクリプトの権限を変更する
chmod 700 perl2.sc
⑥スクリプトを実行
./perl2.sc
⑦mailの確認
mail
 
## 9.Vol.134 –  ログを暗号化してメールで送る

http://www.usupi.org/sysad/134.html
ZIPファイル化して送信する

①ファイルをZIP化する
zip -r message.zip /var/log/messages
②ファイルを解凍する
unzip message.zip
③パスワード付でZIP化する
zip -er message.zip /var/log/messages
パスワード入力
パスワード再入力
④パスワード付ZIPを解凍する
unzip message.zip
パスワードを入力
⑤perlのスクリプトを記載する
vi perl3.sc
⑥作成したスクリプトの権限を変更する
chmod 700 perl3.sc
⑦ディレクトリの作成
mkdir -m 700 /tmp/sysad_134
⑧スクリプトの実行
./perl3.sc
## 10.Vol.207 – rsyslog の設定をしてみる

http://www.usupi.org/sysad/207.html

①実行中のsyslogを確認
ps aux|grep syslog|grep -v grep
②rsyslog.confの書き換え
*.info;mail.none…をコメントアウト
vi /etc/rsyslog.conf
local5.info /var/log/local5.info.log
local5.info /var/log/local5.=info.log
を追加
③rsyslogの再起動
/etc/init.d/rsyslog restart
④ログへの書き込み
logger -p local5.info “This is Test”
logger -p local5.err “This is Err”
⑤書き込んだファイルの確認
tail /var/log/local5*info.log

## 11.Vol.208 – rsyslog ならではの機能を使用する

出力するログファイルのフォーマット変更
http://www.usupi.org/sysad/208.html

**1-メッセージを変更**
ログファイルに出力されるメッセージの形式を変更する

①rsyslog.confの書き換え
vi /etc/rsyslog.conf
1-1.local5.infoの前に次の一行を追加
$template out1,”%timegenerated% %syslogpriority-text% %msg%\n”
1-2.local5.infoを修正
local5.info /var/log/local5-out1.log;out1
②rsyslogの再起動
/etc/init.d/rsyslog restart
③ログへの書き込み
logger -p local5.info “This is Test”
④書き込んだファイルの確認
cat /var/log/local5-out1.log

**2-ログのファイル名を変更**
ログのファイル名を日付にする

①rsyslog.confの書き換え
vi /etc/rsyslog.conf
メッセージを変更で追加した
$template out….を以下に書き換える
$template file1,”/var/log/local5-%$year%-%$month%-%$day%.log”
②rsyslogの再起動
/etc/init.d/rsyslog restart
③ログの出力
date
logger -p local5.notice “This is test”
④書き込んだログ名の確認
ls /var/log で出力したファイルの確認
local5-“日付”.logが出力されたログファイル
⑤書き込んだファイルの確認
cat “④で確認したファイル名”

**3-フィルタで制限**
指定した文字ができたときのみログファイルに出力する

①rsyslog.confの書き換え
vi /etc/rsyslog.conf
ログのファイル名を変更で追記した行の下に以下の三行を追加
local6.*
if $msg contains ‘test’ then /var/log/local6.log
local6.info
②rsyslogの再起動
/etc/init.d/rsyslog restart
③ログの出力
logger -p local6.info “test”
logger -p local6.info “abc”
④書き込んだファイルの確認
tail /var/log/local6*.log

応用:if() and ()という記載方法で複数の条件を設定することも可能

参考URL:
http://www.geocities.jp/yasasikukaitou/rsyslog-filter.html

## 12.Vol.209 – rsyslog でDBに記録する

http://www.usupi.org/sysad/209.html

注意:この章を実践するためにはSQLサーバーが必要
https://centossrv.com/mysql.shtml

①MySQL設定
1.mysql -u root -p<br>
パスワード: vagrant<br>
2.source /usr/share/doc/rsyslog-mysql-5.8.10/createDB.sql<br>
3.grant insert on SystemEvents to rsyslog@192.168.1.xxx identified by 'vagrant';<br>
4.grant insert on SystemEvents to rsyslog@’192.168.1.xxx/255.255.255.0′ identified by 'vagrant';<br>
②rsyslog設定<br>
vi /etc/rsyslog.conf<br>
$ModLoad ommysql.so<br>
*.* :ommysql:192.168.1.xxx,Syslog,rsyslog,vagrant<br>
③rsyslogの再起動<br>
service rsyslog restart<br>
④ログの書き込み<br>
logger -p local5.info “test”<br>
⑤Databaseの確認<br>
mysql -u root -p Syslog<br>
パスワード: vagrant<br>
select ID,ReceivedAt,Facility,Priority,Message from SystemEvents;<br>
※この処理ではログが出力されるたびにDatabaseの書き込みが加わるため確認後はすぐに終了する。<br>