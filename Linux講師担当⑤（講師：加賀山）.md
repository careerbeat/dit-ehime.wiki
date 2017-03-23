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
ldd /usr/sbin/sshd | grep libwrap<br>
②telnetコマンドを使用できるか確認<br>
telnet<br>
※telnetを中断するためには”q”キー+”Enter”を押す<br>
③telnetの設定変更<br>
vi /etc/xinetd.d/telnet<br>
以下の2箇所を修正<br>
1. server = /usr/sbin/tcpd<br>
2. server_flags = /usr/sbin/in.telnetd<br>
/etc/init.d/xinetd restart<br>

④allowの設定変更<br>
vi /etc/hosts.allow<br>
in.telnetd : ALL : spawn (/usr/bin/logger -i -p auth.info \%d\: connected from %h) &<br>
⑤telnetコマンドを試す<br>
telnet localhost<br>
⑥ログファイルの確認<br>
grep logger /var/log/messages<br>

小ネタ:現在はrsyslogを使用しているため、あまり意味はない<br>

## 2.Vol.014 – tcp_wrapper でアクセス制御<br>

http://www.usupi.org/sysad/014.html<br>
Linuxサーバー構築標準教科書.pdf p131～p133の内容<br>

/etc/hosts.deny と /etc/hosts.allowについて<br>
デーモンとクライアントの組み合わせが<br>
/etc/hosts.denyに該当→アクセスを拒否<br>
/etc/hosts.allowに該当→アクセスを許可<br>

①/etc/hosts.denyの設定変更<br>
vi /etc/hosts.deny<br>
sshd : localhost<br>
②sshで接続<br>
ssh dojo@localhost → 接続できないことを確認<br>
ssh dojo@”自分のeth0のIPアドレス” → 接続できることを確認<br>
③/etc/hosts.allow と /etc/hosts.denyの設定変更<br>
vi /etc/hosts.allow<br>
sshd : localhost<br>
vi /etc/hosts.deny<br>
sshd : ALL<br>
④sshで接続<br>
ssh dojo@localhost → 接続できることを確認<br>
ssh dojo@”自分のeth0のIPアドレス” → 接続できないことを確認<br>
⑤/etc/hosts.denyの設定変更(③の別方法)<br>
vi /etc/hosts.deny<br>
sshd : ALL EXCEPT localhost<br>
⑥sshで接続<br>
ssh dojo@localhost → 接続できることを確認<br>
ssh dojo@”自分のeth0のIPアドレス” → 接続できないことを確認<br>

## 3.Vol.015 – tcp_wrapper 完結編<br>

http://www.usupi.org/sysad/015.html<br>

tcp_wrapperの導入について<br>
最初からがちがちに設定を行うと、今まで動いていたサービスが動かなる恐れがあるため、少しずつ制限を加えていくことを推奨<br>
例SSHを管理者のマシンであるlocalhostしか許可しないようにするにはhosts.denyに<br>
sshd : ALL EXCEPT localhost<br>
と追加を行う<br>
反対にサーバーを仕立てあげる場合はデフォルトを全部拒否にしておいて、許可したい条件のみ記述する方法が好ましい<br>

実際の設定手順<br>
いきなりdenyやallowに反映させることはリスクがあるそのためのコマンドが<br>
tcpdchkとtcpdmatch<br>

カレントディレクトリにある allowとdenyファイルの確認<br>
①ファイルのコピー<br>
cp /etc/hosts.allow /hosts.allow<br>
cp /etc/hosts.deny /hosts.deny<br>
②正常に動作するか確認<br>
tcpdmatch -d sshd localhost<br>
accessの項目がgrantedなら許可、deniedなら拒否<br>

## 4.Vol.016 – syslog を管理する
## 5.Vol.017 – syslog を集中管理する

http://www.usupi.org/sysad/016.html<br>
http://www.usupi.org/sysad/017.html<br>

①/etc/syslog.confを確認<br>
cat /etc/syslog.conf<br>
②実行中のsyslogを確認<br>
ps aux|grep syslog|grep -v grep<br>

注意:CentOS6.0から /etc/syslog.confがなくなって/etc/rsyslog.confが代用<br>

syslogとrsyslogについて<br>
・共通点<br>
どちらもUNIX系のOSにおけるシステム関連のログを記録するための仕組み<br>
・相違点<br>
rsyslogの方ができることが多い<br>
データベースへのログ保存やTCP転送のログ保存といった機能の搭載<br>
・小ネタ<br>
「rsyslog」の頭文字「R」は「reliable(信頼できる)」という意味で、syslogより高い信頼性を実現することを目標として開発<br>
まとめ<br>
rsyslogはsyslogの進化版<br>

参考:http://wa3.i-3-i.info/diff238syslog.html<br>

## 6.Vol.018 – ログをローテーションする<br>

http://www.usupi.org/sysad/018.html<br>

①/etc/logrotate.confを確認する<br>
cat /etc/logrotate.conf<br>
weekly…周期<br>
rotate 4 … ログの保存期間<br>
include…指定したファイルを読込む<br>
②ログを変えたことをsyslogdに知らせるファイルの確認<br>
cat /etc/logrotate.d/syslog<br>
③logrotateを実行する<br>
logrotate /etc/logrotate.conf<br>
※すでに実行済みなため特に意味はない<br>

## 7.Vol.132 – ログを集計してグラフにする<br>

http://www.usupi.org/sysad/132.html<br>

①perlのスクリプトを記載する<br>
vi perl.sc<br>

②作成したスクリプトの権限を変更する<br>
chmod 700 perl.sc<br>
③スクリプトを実行する<br>
./perl.sc /var/log/maillog<br>

## 8.Vol.133 – 特定のログをメールで通知する

http://www.usupi.org/sysad/133.html<br>
ログインに失敗したときにログの検知をしてメールで通知<br>
/var/log/secureに書き込まれるログが対象<br>
①パイプを作成<br>
mkfifo -m 600 /var/log/authpriv<br>
②rsyslogの再起動<br>
/etc/init.d/rsyslog restart<br>
④perlのスクリプトを記載する<br>
vi perl2.sc<br>

⑤作成したスクリプトの権限を変更する<br>
chmod 700 perl2.sc<br>
⑥スクリプトを実行<br>
./perl2.sc<br>
⑦mailの確認<br>
mail<br>
 
## 9.Vol.134 –  ログを暗号化してメールで送る

http://www.usupi.org/sysad/134.html<br>
ZIPファイル化して送信する<br>

①ファイルをZIP化する<br>
zip -r message.zip /var/log/messages<br>
②ファイルを解凍する<br>
unzip message.zip<br>
③パスワード付でZIP化する<br>
zip -er message.zip /var/log/messages<br>
パスワード入力<br>
パスワード再入力<br>
④パスワード付ZIPを解凍する<br>
unzip message.zip<br>
パスワードを入力<br>
⑤perlのスクリプトを記載する<br>
vi perl3.sc<br>
⑥作成したスクリプトの権限を変更する<br>
chmod 700 perl3.sc<br>
⑦ディレクトリの作成<br>
mkdir -m 700 /tmp/sysad_134<br>
⑧スクリプトの実行<br>
./perl3.sc<br>
## 10.Vol.207 – rsyslog の設定をしてみる<br>

http://www.usupi.org/sysad/207.html<br>

①実行中のsyslogを確認<br>
ps aux|grep syslog|grep -v grep<br>
②rsyslog.confの書き換え<br>
*.info;mail.none…をコメントアウト<br>
vi /etc/rsyslog.conf<br>
local5.info /var/log/local5.info.log<br>
local5.info /var/log/local5.=info.log<br>
を追加<br>
③rsyslogの再起動<br>
/etc/init.d/rsyslog restart<br>
④ログへの書き込み<br>
logger -p local5.info “This is Test”<br>
logger -p local5.err “This is Err”<br>
⑤書き込んだファイルの確認<br>
tail /var/log/local5*info.log<br>

## 11.Vol.208 – rsyslog ならではの機能を使用する

出力するログファイルのフォーマット変更<br>
http://www.usupi.org/sysad/208.html<br>

**1-メッセージを変更**<br>
ログファイルに出力されるメッセージの形式を変更する<br>

①rsyslog.confの書き換え<br>
vi /etc/rsyslog.conf<br>
1-1.local5.infoの前に次の一行を追加<br>
$template out1,”%timegenerated% %syslogpriority-text% %msg%\n”<br>
1-2.local5.infoを修正<br>
local5.info /var/log/local5-out1.log;out1<br>
②rsyslogの再起動<br>
/etc/init.d/rsyslog restart<br>
③ログへの書き込み<br>
logger -p local5.info “This is Test”<br>
④書き込んだファイルの確認<br>
cat /var/log/local5-out1.log<br>

**2-ログのファイル名を変更**<br>
ログのファイル名を日付にする<br>

①rsyslog.confの書き換え<br>
vi /etc/rsyslog.conf<br>
メッセージを変更で追加した<br>
$template out….を以下に書き換える<br>
$template file1,”/var/log/local5-%$year%-%$month%-%$day%.log”<br>
②rsyslogの再起動<br>
/etc/init.d/rsyslog restart<br>
③ログの出力<br>
date<br>
logger -p local5.notice “This is test”<br>
④書き込んだログ名の確認<br>
ls /var/log で出力したファイルの確認<br>
local5-“日付”.logが出力されたログファイル<br>
⑤書き込んだファイルの確認<br>
cat “④で確認したファイル名”<br>

**3-フィルタで制限**<br>
指定した文字ができたときのみログファイルに出力する<br>

①rsyslog.confの書き換え<br>
vi /etc/rsyslog.conf<br>
ログのファイル名を変更で追記した行の下に以下の三行を追加<br>
local6.*<br>
if $msg contains ‘test’ then /var/log/local6.log<br>
local6.info<br>
②rsyslogの再起動<br>
/etc/init.d/rsyslog restart<br>
③ログの出力<br>
logger -p local6.info “test”<br>
logger -p local6.info “abc”<br>
④書き込んだファイルの確認<br>
tail /var/log/local6*.log<br>

応用:if() and ()という記載方法で複数の条件を設定することも可能<br>

参考URL:<br>
http://www.geocities.jp/yasasikukaitou/rsyslog-filter.html<br>

## 12.Vol.209 – rsyslog でDBに記録する<br>

http://www.usupi.org/sysad/209.html<br>

注意:この章を実践するためにはSQLサーバーが必要<br>
https://centossrv.com/mysql.shtml<br>

①MySQL設定<br>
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