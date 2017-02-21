# Hack#1 セキュアなマウントポイントの設定
## 概要
## 実践
> mount -o nodev,noexec,nosuid /dev/sda1 /boot

> mount -o ro /dev/sda1 /boot

* 「ro」オプションでreadonlyにするとファイル権限は変わらないが、mountしたファイルシステム内のファイルを変更しようとすると警告が出る。
* 既存のディレクトリに新ファイルシステムをマウントすると、既存のファイルやサブディレクトリは可視できなくなる。新ファイルシステムをアンマウントすると再び可視できるようになる。（参考：バインドマウント）

### LVM(Logicl Volume Manager)
* 複数台のハードディスクを1グループにまとめ、論理ボリュームと呼ばれる単位でパーティションを提供する仕組み
* ディスクデバイスの管理が柔軟にできる

# Hack#2 SUIDおよびSGIDプログラムの調査
## 概要
## 実践
> find / \( -perm 4000 -o -perm 2000 \) -type f -exec ls -la {} \;

* 「{}」 実行結果を返す場所を指定
* 「\」 findコマンドの終了を示す「;」として認識させるために「;」をエスケープさせる
* 「-4000」 SUIDを指定
* 「-2000」 SGIDを指定
* 「-perm」 検索対象のパーミッションを指定
* 「-type」 ファイルタイプを指定するもので、「f」 が通常ファイルタイプを指定
* 「-exec」 findコマンドを実行し終わった後に実行させるコマンドを指定できる（複数可） 「+」 or 「;」で繋げられる

>find / \( -perm 4000 -o -perm 2000 \) -type f -exec file {} \; | grep -v ELF

 * SUIDとSGIDの脅威はシェルスクリプトであることが多い
 * -execオプションを変更しスクリプトを検索できるようにする
 * ELF（実行型バイナリファイル）を含まない行を抽出

# Hack#3 書き込みパーミッション設定が甘いディレクトリの捜索
## 概要
## 実践
> find / -type d \( -perm -g+w -o -perm -o+w \) -exec ls -lad {} \;

* 「グループ」と「その他ユーザ」に書き込み権限があるディレクトリを検索し、表示する

> find / -type d \( -perm -g+w -o -perm -o+w \) -not -perm -a+t -exec ls -lad {} \;

* 書き込み権限があり、stickyビットが設定されてないディレクトリを抽出する

### stickyビット
* stickyビットの設定されたディレクトリでは、すべてのユーザがファイル・ディレクトリを書き込めるが、所有者だけ（rootは除く）しか削除できない

> drwxrwxrw**t** root root

# Hack#4  POSIX ACLで柔軟な権限を設定
## 概要
## 実践
* CentOS 6でインストール時に設定されたデバイスで、そのファイルシステムがext4の場合、デフォルトマウントオプションにACLが設定され、
ACLが有効化された状態になっている

> mount -o acl /dev/sda1 /boot

* マウントされたファイルシステムでaclが使用可能になる

> tune2fs -l デバイス名

* [デバイス名]のデバイスにデフォルトでACLが設定されているか確認する

> tune2fs -o acl デバイス名

* [デバイス名]のデバイスのデフォルトマウントオプションにACLを設定する

### aclの設定変更、確認
> setfacl -m u:cent:rwx,g::r-x,o:r-x myfile

> setfacl -m d:u::rwx mydirecotry

* u:cent:rwx ユーザ名"cent"にrwx権限を付与

* g::r-x すべてのグループにrx権限を付与

* o:r-x その他ユーザにrx権限を付与

* d:u::rwx ディレクトリを権限対象とする

> getfacl 対象のファイル or ディレクトリ

* aclの設定を確認する

# Hack#5 ログの改ざん防止
## 概要
## 実践
> chattr [オプション] [属性] ファイル名

> chattr +a test

* 「test」ファイルに追記のみ許可を設定
* 「a」が追記のみ許可を指す　それを「+」で付与、「-」で削除する

> lsattr

* 拡張ファイル属性「上記の a など」が設定されているかが確認できる

### capability機能
* 「追記のみ許可」属性の削除を許さない設定を行える
* lcapユーティリティでrootに対して「追記のみ許可」属性の変更を禁止できる

# Hack#6 管理権限の分担化
## 概要
## 実践
* デフォルトはすべてのユーザーがsudoコマンドでrootとしてコマンド実行ができてしまう
* visudoでsudoコマンドが使えるユーザーを正しく設定する

### visudoのユーザーリスト書式
> ユーザー名　ホスト名＝（実際のユーザ名）　コマンド

ex1)

> root ALL=(ALL) ALL

> 全てのユーザが全てのコマンドをsudo（root権限）で実行できる

ex2)

> dojo dojo.local=(ALL) /bin/ls

> dojo        対象のユーザ (dojoユーザにこの設定を割り当てる)

> dojo.local  sudoコマンドが使えるホスト（dojo.local上のみでsudoが使える）

> (ALL)       ALLとして実行する（全てのユーザの権限を持った状態で実行する）

> /bin/ls     sudoで実行を許可するコマンド（lsコマンドがsudoで実行できる）

ex3)

> %dojogroup dojo.local=(ALL) /bin/ls

> %dojogroup      対象のグループ (dojogroupグループにこの設定を割り当てる)

> エイリアスで指定することも可

# Hack#7 暗号シグネチャの自動検証
## 概要
## 実践
> gpg --verify bind-9.11.0-P2.tar.gz.asc bind-9.11.0-P2.tar.gz

* Apache 1.3.28配布ファイルのシグネチャの正当性をGnuPGで検証

> gpg --recv-keys 鍵ID

* 認証行う。「正しい署名」や「Good signature」が表示されればOK。指定の鍵IDの公開鍵を取得する。

# Hack#8 ネットワークサービスのチェック
## 概要
## 実践


### リスン状態のポートとそれを利用しているプロセスの一覧を表示
```
# netstat -luntp
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address               Foreign Address             State       PID/Program name
tcp        0      0 0.0.0.0:111                 0.0.0.0:*                   LISTEN      1141/rpcbind
tcp        0      0 0.0.0.0:59763               0.0.0.0:*                   LISTEN      1163/rpc.statd
tcp        0      0 0.0.0.0:22                  0.0.0.0:*                   LISTEN      1315/sshd
tcp        0      0 127.0.0.1:25                0.0.0.0:*                   LISTEN      1415/master
tcp        0      0 :::59429                    :::*                        LISTEN      1163/rpc.statd
tcp        0      0 :::111                      :::*                        LISTEN      1141/rpcbind
tcp        0      0 :::22                       :::*                        LISTEN      1315/sshd
tcp        0      0 ::1:25                      :::*                        LISTEN      1415/master
udp        0      0 0.0.0.0:36836               0.0.0.0:*                               1163/rpc.statd
udp        0      0 0.0.0.0:111                 0.0.0.0:*                               1141/rpcbind
udp        0      0 0.0.0.0:892                 0.0.0.0:*                               1141/rpcbind
udp        0      0 127.0.0.1:915               0.0.0.0:*                               1163/rpc.statd
udp        0      0 0.0.0.0:68                  0.0.0.0:*                               2560/dhclient
udp        0      0 :::111                      :::*                                    1141/rpcbind
udp        0      0 :::892                      :::*                                    1141/rpcbind
udp        0      0 :::60430                    :::*                                    1163/rpc.statd
```

| オプション | 説明 |
|---|---|
| -l | リスン状態のソケットのみを表示 |
| -u | UDPソケットを表示 |
| -n | ホストやユーザーの名前解決を行わない(IPアドレスを表示) |
| -t | TCPソケットを表示 |
| -p | PIDとプロセス名を表示 |

- 「Local Address」のカラムに「0.0.0.0:22」と数字が表示されています。
これの行はローカルアドレスで使用しているポート番号の一つであり、末尾の22はプログラム名のsshdという表示からsshのデーモンが使用していることがわかります。
- デフォルトで設定されている一般的なポート番号の一覧などは[Wikipedia](https://ja.wikipedia.org/wiki/%E3%83%9D%E3%83%BC%E3%83%88%E7%95%AA%E5%8F%B7#.E3.83.9D.E3.83.BC.E3.83.88.E7.95.AA.E5.8F.B7.E4.B8.80.E8.A6.A7)で確認できます。

### 上記で使用されているプログラムを検索・確認

- プログラム名のカラムに表示されている内容は　`/etc/services` で一覧が確認できます。
よって、 `grep` というコマンドを使って、ポート番号から検索をかけることができます.
※かならずしも `/etc/services` の中に `netstat` コマンドで表示されているプログラムが出てくるとは限りません。あくまでも参考として確認してください。

```
# grep -w 22 /etc/services
ssh             22/tcp                  # The Secure Shell (SSH) Protocol
ssh             22/udp                  # The Secure Shell (SSH) Protocol
ssh             22/sctp                 # SSH
c1222-acse      1153/tcp                # ANSI C12.22 Port
c1222-acse      1153/udp                # ANSI C12.22 Port
```

### lsofで使用中プロセスの確認

- lsofはlist of open filesの略であり、その名の通り、現在開いているプロセスとそれにまつわる情報をリストアップする
 
```
# lsof -i -n | egrep 'COMMAND|LISTEN'
COMMAND    PID    USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
rpcbind   1141     rpc    8u  IPv4  10844      0t0  TCP *:sunrpc (LISTEN)
rpcbind   1141     rpc   11u  IPv6  10849      0t0  TCP *:sunrpc (LISTEN)
rpc.statd 1163 rpcuser    9u  IPv4  10946      0t0  TCP *:59763 (LISTEN)
rpc.statd 1163 rpcuser   11u  IPv6  10954      0t0  TCP *:59429 (LISTEN)
sshd      1315    root    3u  IPv4  11254      0t0  TCP *:ssh (LISTEN)
sshd      1315    root    4u  IPv6  11256      0t0  TCP *:ssh (LISTEN)
master    1415    root   12u  IPv4  11615      0t0  TCP 127.0.0.1:smtp (LISTEN)
master    1415    root   13u  IPv6  11617      0t0  TCP [::1]:smtp (LISTEN)
```

| オプション | 説明 |
|---|---|
| -i | ソケットリストの表示 |
| -n | ホストやユーザーの名前解決を行わない(IPアドレスを表示) |

- リスン状態のポートとそれを利用しているプロセスの一覧を表示
- 'COMMAND|LISTEN'：TCPソケットを表示するパターン
- 'COMMAND|LISTEN|UDP'：UDPソケットを表示するパターン

# Hack#9 サービスのネットワーク利用を制御
## 概要
## 実践
### Apacheの場合

#### Apacheの設定ファイルにListenディレクティブを記述

> 指定したIPアドレスを持つインタフェースのみの80番ポートをリスンさせる

```
# vi /etc/httpd/conf/httpd.conf
```
以下を追加
```
Listen [IPアドレス]:80
```

[IPアドレス]の検索方法
```
$ ifconfig
```
`eth1` に設定されているIPアドレス（VHの場合192.168から始まる可能性大）


### mysqlの場合
* /etc/my.cnfの[mysqld]に以下を記述

>skip-networking

> MySQLにドメインソケットを使った通信を行わせない

# Hack#10 サンドボックスによる実行環境の制限
## 概要
## 実践

###  サンドボック環境でbashを使えるようにする

- サンドボックスとするディレクトリ「chroot_test」を作成
```
# mkdir -p /chroot_test/bin
```
- サンドボックス上で実行したいコマンドを同じ構成でサンドボックスにコピー
- 今回はbashを使用したいため、rootにあるbashを新しいサンドボックスにコピーする
```
cp /bin/bash /chroot_test/bin
```
-  サンドボックス環境でbashを動かしてみる
```
# chroot /chroot_test /bin/bash
chroot: failed to run command `/bin/bash': No such file or directory
```
※エラーが出ると思います
- 「bash」コマンドを実行する上で、ライブラリが足りてません。
- 必要なライブラリを調べるために `ldd` というコマンドを使います。
```
# ldd /bin/bash
	linux-vdso.so.1 =>  (0x00007ffddfdd8000)
	libtinfo.so.5 => /lib64/libtinfo.so.5 (0x00007ff5b79f4000)
	libdl.so.2 => /lib64/libdl.so.2 (0x00007ff5b77f0000)
	libc.so.6 => /lib64/libc.so.6 (0x00007ff5b745b000)
	/lib64/ld-linux-x86-64.so.2 (0x00007ff5b7c1d000)
```
- ここで、本とファイル構成が違うことがわかります。（僕の場合はlibではなくlib64、そしてtlsがない）
- 本通りにやってしまうと、コマンド実行時に以下のようなエラーが出ると思います
```
cp: cannot stat `libtinfo.so.5': No such file or directory
cp: cannot stat `libdl.so.2': No such file or directory
cp: cannot stat `libc.so.6': No such file or directory
cp: cannot stat `ld-linux-x86-64.so.2': No such file or directory
```
- よく見ると本と僕の `/bin/bash` の出力結果が違うことがわかります。
- サンドボックスを設定する時には自分のマシンの/bin/bashと同じ構成でサンドボックスにコピーする必要があります。
- 以下のように変更してみましょう。
```
# mkdir -p /chroot_test/lib64 && \
(cd /lib64; \
cp libtinfo.so.5 libdl.so.2 libc.so.6 ld-linux-x86-64.so.2 /chroot_test/lib64)
```
これは、以下を行っているのと、同じことです。
```
# mkdir -p /chroot_test/lib64
# cd /lib64;
# cp libtinfo.so.5 /chroot_test/lib64
# cp libdl.so.2 /chroot_test/lib64
# cp libc.so.6 /chroot_test/lib64
# cp ld-linux-x86-64.so.2 /chroot_test/lib64
```
※ コピーしているファイルが上記で `ldd` した時のファイルと同じだということがわかります

これでもう一度実行してみましょう
```
# chroot /chroot_test /bin/bash
bash-4.1# 
```
これでサンドボックス環境でbashが使えることを確認できます。

# Hack#11 ProFTPD（TODO：調査継続中）
## 概要
## 実践
1. "https://centossrv.com/mysql.shtml"を参考にMySQLをインストールする（下記ステップができればオッケー）
  - MySQLインストール
  - MySQL設定
  - MySQL起動
  - MySQL初期設定
1. proftpdのソースアーカイブをダウンロードする
```
$ wget ftp://ftp.proftpd.org/distrib/source/proftpd-1.3.6rc4.tar.gz
```
1. proftpdのソースアーカイブを展開する
```
$ tar xvzf proftpd-1.3.6rc4.tar.gz
```
1. proftpdをビルドする
```
$ cd proftpd-1.3.6rc4
$ ./configure --with-modules=mod_sql:mod_sql_mysql --with-includes=/usr/include/mysql/ \
--with-libraries=/usr/lib64/mysql/
```
- mod_sqlはproftpdの認証機構のバックエンドとしてSQLデータベースを利用するためのモジュール
- 今回はMySQLをproftpdの認証機構のバックエンドとして利用する

1. proftpdをインストールする
```
$ make && make install
```
※ proftpd-1.3.6rc4/配下で行う

1. FTP用UNIXアカウントを作成する
```
# groupadd -g 111 ftpgroup
# useradd -u 111 -s /bin/false -d /bin/null -c "proftpd user" -g ftpgroup ftpuser
```
* このアカウントをMySQLで管理するバーチャルユーザとマッピングする

1. proftpd用データベースとdbユーザを作成する
- 以前のチュートリアルで設定したパスワードでログイン
```
$ mysql -uroot -p
```
- proftpd用データベースを読み出し専用とし、ユーザ名を「proftpd」、パスワードを「secret」としてdbユーザを作成
```
mysql> create database proftpd;
mysql> GRANT SELECT ON proftpd.* TO proftpd@localhost IDENTIFIED BY 'secret';
```

1. FTPグループの管理テーブル（ftpgroup）を作成する
```
mysql> CREATE TABLE ftpgroup (
groupname varchar(30) NOT NULL default '',
gid int(11) NOT NULL default '0',
members varchar(255) default NULL
) TYPE=MyISAM;
```

1. FTPユーザの管理テーブル（ftpuser）を作成する
```
mysql> CREATE TABLE ftpuser (
userid varchar(30) NOT NULL default '',
passwd varchar(30) NOT NULL default '',
uid int(11) default NULL,
gid int(11) default NULL,
homedir varchar(255) default NULL,
shell varchar(255) default NULL,
UNIQUE KEY uid (uid),
UNIQUE KEY userid (userid)
) TYPE=MyISAM;
```
bashに戻る
```
mysql> exit;
```

1. /usr/local/etc/proftpd.confを編集する
```
$ vi /usr/local/etc/proftpd.conf
```
  - 以下の内容を追加
```
SQLConnectInfo proftpd proftpd secret #データベースの接続情報
SQLAuthTypes Plaintext Crypt #認証方式
SQLAuthenticate users groups
SQLUserInfo ftpuser userid passwd uid gid homedir shell
SQLGroupInfo ftpgroup groupname gid members
SQLMinUserGID 111 #ログインを許可するグループIDの最小値
SQLMinUserUID 111 #ログインを許可するユーザIDの最小値
```
  - 以下の内容を編集（30行目付近）
```
#Group nogroup 
Group nobody
```
1. FTPグループの管理テーブル（ftpgroup）に実UID、実GIDをマッピングするデータを投入する
```
$ mysql -uroot-p
mysql> INSERT INTO `ftpgroup` (`groupname`, `gid`, `members`) VALUES ('ftpgroup', 111, 'ftpuser');
```
1. FTPユーザの管理テーブル（ftpuser）にユーザーデータを投入する
```
mysql> INSERT INTO `ftpuser` (`userid`, `passwd`, `uid`, `gid`, `homedir`, `shell`) VALUES ('user1', 'secret', 111, 111, '/home/user1', '/sbin/nologin');
```

1. FTPユーザのホームディレクトリを作成する
```
mkdir -p /home/user1
chown 111:111 /home/user1
```
 * 所有者をMySQLのユーザとマッピングしているUNIXユーザの所有者とグループに変更する

1. proftpdを起動する
```
$ /usr/local/sbin/proftpd
```

1. ユーザ名「user1」、パスワード「secret」でftpクライアントからログインする

# HACKS#12 スタックへの攻撃防止
## 概要
## 実践
### 「ProPolice」でバッファオーバーフローを検出する

1. gccにProPoliceのパッチを適用する

1. コンパイルする

 > ex）gcc -fstack-ptotector -o sample sample.c

* ProPoliceが適用されている場合

 * バッファオーバーフローが検出されるとsyslogに以下のように記録される

 > ex）

 > sample: stack overflow in function main

 > /kernel: pid xxxxx (sample), uid xxxx: exited on signal 6 (core dumped) 

* ProPoliceが適用されていない場合、下記のようなエラーが表示される

 > cc1: error: unrecognized command line option "-fstack-ptotector"

※ProPoliceのパッチを提供しているサイトが見つかっていない（2017/02/20現在）

### 「LibSafe」でバッファーオーバーフローを防止する

1. libsafeのソースアーカイブをダウンロードする
```
$ wget http://pkgs.fedoraproject.org/repo/pkgs/libsafe/libsafe-2.0-16.tgz/6b7b6e6df84d4afb469ccc66d04fc24d/libsafe-2.0-16.tgz
```

1. libsafeのソースアーカイブを展開してインストールする
```
$ tar xvzf libsafe-2.0-16.tgz
$ cd libsafe-2.0-16
$ make install
```

1. 下記のサンプルプログラムを「sample.c」という名前で作成し、コンパイルする
```
# [サンプルプログラム]
int main(int argc, char *argv[]) {
  char buffer[512];

  gets(buffer);
  return 0;
}
```

1. libsafeをロードする
```
export LD_PRELOAD=libsafe.so.2
```
* これで「ldd sample」で必要な共有ライブラリを表示すると、libsafeがロードされていることが分かる
* libsafeを利用すると、gets()やstrcpy()などの危険性の高い関数を安全なものに置き換えてくれる

# HACKS#13 コマンドバイナリの改ざんに備える
## 概要
## 実践

1. busyboxをダウンロード
1. 「busybox-1.4.1.tar.bz2」を解凍
1. 「busybox-1.4.1.tar」を展開
1. 「busybox-1.4.1」のフォルダーに移動
```
# cd ~
# wget https://busybox.net/downloads/busybox-1.4.1.tar.bz2
# bunzip2 busybox-1.4.1.tar.bz2
# tar xvf busybox-1.4.1.tar
# cd busybox-1.4.1
```

1. make menuconfigでメニュー画面からBusyBoxの設定を行える

 > デフォルトで良い場合はしなくてよい

 > デフォルトのコマンドはhalt, mesg, poweroff, reboot, start-top-deamon, tr, watchdogの7つ

 > 今回は

 > 「Coreutils」からls,cat

 > 「Process Utilities」からps,top

 > を選択

1. "make"でコンパイルする

1. "make CONFIG_PREFIX=ディレクトリ install"で指定したディレクトリにBusyBoxをインストールする

1. "make install"カレントディレクトリ上の「_install」ディレクトリにBusyBoxをインストールする

1. "busybox ls"でbusyboxのlsコマンドを実行する

1. "rm /bin/ls"で「/bin/ls」を削除し、コマンドを使えないようにする

1. "busybox ls"を実行すると、lsコマンドが削除されても「busybox」のlsコマンドが実行できる

# HACKS#14 Systraceによるシステムコールの制限（TODO：調査継続中）
## 概要
## 実践

# HACKS#15 Systraceポリシーの自動生成（TODO：調査継続中）
## 概要
## 実践