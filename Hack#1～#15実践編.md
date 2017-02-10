================================= Hack#1 セキュアなマウントポイントの設定 =================================
umount /dev/sda1
mount -o nodev,noexec,nosuid /dev/sda1 /boot
mount -o ro /dev/sda1 /boot
「ro」でreadonlyにするとファイル権限は変わっていないが、viでmountしたファイルシステム内のファイルを書き換えようとすると「readonly」の警告が出て、はじかれる
・既にファイルシステムがマウントされている処にマウントすると、元あったファイルシステムはアンマウントされ、新しいファイルシステムがマウントされる
そして、新しくマウントしたファイルシステムをアンマウントすると、元あったファイルシステムがマウントされる。
・新しいfsがマウントされているとき、元あったfsの行方は？
・バインドマウントのおかげ？要調査
[LVM(Logicl Volume Manager)]
・ユーザーが扱うパーティションとして、論理ボリュームと呼ばれる単位
・ファイルシステムの概念を自習
================================= Hack#2 SUIDおよびSGIDプログラムの調査 =================================
find / \( -perm 4000 -o -perm 2000 \) -type f -exec ls -la {} \;
「{}」 実行結果を返す場所を指定
「\」 findコマンドの終了を示す「;」として認識させるために「;」をエスケープさせる
「-4000」 SUIDを指定
「-2000」 DGIDを指定
「-perm」 検索対象のパーミッションを指定
「-type」 ファイルタイプを指定するもので、「f」 が通常ファイルタイプを指定
「-exec」 findコマンドを実行し終わった後に実行させるコマンドを指定できる（複数可） 「+」 or 「;」で繋げられる
find / \( -perm 4000 -o -perm 2000 \) -type f -exec file {} \; | grep -v ELF
・SUIDとSGIDが設定されたスクリプトの検出　（なぜこのコマンドでできた？要調査）
・ELFを含まない行を抽出
=============================== Hack#3 書き込みパーミッション設定が甘いディレクトリの捜索 ===============================
find / -type d \( -perm -g+w -o -perm -o+w \) -exec ls -lad {} \;
・「グループ」と「その他ユーザ」に書き込み権限があるディレクトリを検索し、表示する
find / -type d \( -perm -g+w -o -perm -o+w \) -not -perm -a+t -exec ls -lad {} \;
・書き込み権限があり、stickyビットが設定されてないディレクトリを抽出する
「stickyビット」
・すべてのユーザーがファイル・ディレクトリを書き込めるが、所有者だけ（rootは除く）しか削除できなくなる。
drwxrwxrwt root root
         ↑
         stickyビット
================================= Hack#4  POSIX ACL で柔軟な権限を設定 =================================
・CentOS　6 でインストール時に設定されたデバイスで、そのファイルシステムがext4の場合、デフォルトマウントオプションにACLが設定され、
ACLが有効化された状態になっている
mount -o acl /dev/sda1 /boot
・マウントされたファイルシステムでaclが使えるようになる
tune2fs -l デバイス名
・デフォルトでACLが設定されているか確認するコマンド
tune2fs -o acl /dev/sda1
・フォルトマウントオプションにACLを設定するコマンド
setfacl -m u:cent:rwx,g::r-x,o:r-x myfile
setfacl -m d:u::rwx mydirecotry
・aclの設定を変更するコマンド
u:cent:rwx ユーザ名"cent"にrwx権限を付与
g::r-x すべてのグループにrx権限を付与
o:r-x その他ユーザにrx権限を付与
d:u::rwx ディレクトリを権限対象とする
・getfacl 対象のファイル、ディレクトリ
aclの設定を確認する
================================= HACK#5 ログの改ざん防止 =================================
chattr [オプション] [属性] ファイル名
chattr +a test
・「test」ファイルに追記のみ許可を設定
・「a」が追記のみ許可を指す　それを「+」で付与、「-」で削除する
「lsattrコマンド」
拡張ファイル属性「上記の a など」が設定されているかが確認できる
capability機能
・「追記のみ許可」属性の削除を許さない設定を行える
・lcapユーティリティでrootに対して「追記のみ許可」属性の変更を禁止できる
================================= HACK#6 管理権限の分担化 =================================
・デフォルトはすべてのユーザーがsudoコマンドでrootとしてコマンド実行ができてしまう
・visudo でsudoコマンドが使えるユーザーを正しく設定する
ユーザーリスト書式
ユーザー名　ホスト名＝（実際のユーザ名）　コマンド
visudo一部抜粋
--------------------------------------------------------------
root ALL=(ALL) ALL
--------------------------------------------------------------
全てのユーザが全てのコマンドをsudo（root権限）で実行できる
--------------------------------------------------------------
dojo dojo.local=(ALL) /bin/ls
--------------------------------------------------------------
dojo        対象のユーザ (dojoユーザにこの設定を割り当てる)
dojo.local  sudoコマンドが使えるホスト（dojo.local上のみでsudoが使える）
(ALL)       ALLとして実行する（全てのユーザの権限を持った状態で実行する）
/bin/ls     sudoで実行を許可するコマンド（lsコマンドがsudoで実行できる）
--------------------------------------------------------------
%dojogroup dojo.local=(ALL) /bin/ls
--------------------------------------------------------------
%dojogroup      対象のグループ (dojogroupグループにこの設定を割り当てる)
・エイリアスで指定することも可
================================= HACK#7 暗号シグネチャの自動検証 =================================
・Apach 1.3.28配布ファイルのシグネチャの正当性をGnuPG 
gpg --verify bind-9.11.0-P2.tar.gz.asc bind-9.11.0-P2.tar.gz
・認証行う 「正しい署名」や「Good signature」が表示されればOK
gpg --recv-keys 鍵ID
指定の鍵IDの公開鍵を取得する
HACKS#10 サンドボックスによる実行環境の制限
mkdir -p /chroot_test/bin
・サンドボックスとするディレクトリ「chroot_test」を作成
・
cp /bin/bash /chroot_test/bin
・サンドボックス上で実行したいコマンドを同じ構成でサンドボックスにコピー
ldd /bin/bash
・「bash」コマンドの実行に必要なファイルを調べる
[例]
linux-vdso.so.1 =>  (0x00007ffec9eff000)
libtinfo.so.5 => /lib64/libtinfo.so.5 (0x000000378ec00000)
libdl.so.2 => /lib64/libdl.so.2 (0x000000377ec00000)
libc.so.6 => /lib64/libc.so.6 (0x000000377f000000)
/lib64/ld-linux-x86-64.so.2 (0x000000377e800000)
・上記のファイルを同じ構成になるようにサンドボックスにコピーする
chroot /chroot_test /bin/bash
・「bash」コマンドを「/chroot_test」上で動作させる
ldd /bin/bash
・bashの実行に必要なライブラリを調べるにはiddコマンドを使用する
================================= HACKS#13 コマンドバイナリの改ざんに備える =================================
https://busybox.net/downloads/
上記URLから「busybox-1.4.1.tar.bz2」をダウンロード
bunzip2 busybox-1.4.1.tar.bz2
・「busybox-1.4.1.tar.bz2」を解凍
tar svf busybox-1.4.1.tar
・「busybox-1.4.1.tar」を展開
cd busybox-1.4.1
・展開されたフォルダ「busybox-1.4.1」に移動
make menuconfig
・メニュー画面からBusyBoxの設定を行える
・デフォルトで良い場合はしなくてよい
＞halt, mesg, poweroff, reboot, start-top-deamon, tr, watchdogの７つ
今回は
「Coreutils」からls,cat
「Process Utilities」からps,top
を選択
make
・コンパイル
make CONFIG_PREFIX=ディレクトリ install
・指定したディレクトリにBusyBoxをインストールする
make install
・カレントディレクトリ上の「_install」ディレクトリにBusyBoxをインストールする
busybox ls
・busyboxのlsコマンドを実行する
rm /bin/ls
ls -l
・「/bin/ls」を削除し、コマンドを使えないようにする
busybox ls
・lsコマンドが削除されても、「busybox」のlsコマンドが実行できる
================================= HACKS#11 ProFTPD =================================
※※※※※※※※※※※※※※※※　調査中（未完了　土日作業を行う予定）　※※※※※※※※※※※※※※※※
ftp://ftp.proftpd.org/distrib/source/proftpd-1.3.6rc4.tar.gz
「proftpd-1.3.6rc4.tar.gz」をダウンロード
tar zxvf proftpd-1.3.6rc4.tar.gz
・解凍
cd proftpd-1.3.6rc4
・ディレクトリ
./configure --with-modules=mod_sql:mod_sql_mysql --with-includes=/usr/l
ocal/mysql/include --with-libraries=/usr/local/mysql/lib
・設定
cd contrib
・設定ファイル
参考URL
http://ja.528p.com/linux/centos/SH005-proftpd.html
================================= HACKS#12 スタックへの攻撃防止 =================================
※※※※※※※※※※※※※※※※　未着手（土日作業を行う予定）　※※※※※※※※※※※※※※※※
================================= HACKS#14 Systraceによるシステムコールの制限 =================================
※※※※※※※※※※※※※※※※　未着手（土日作業を行う予定）　※※※※※※※※※※※※※※※※
================================= HACKS#15 Systraceポリシーの自動生成 =================================
※※※※※※※※※※※※※※※※　未着手（土日作業を行う予定）　※※※※※※※※※※※※※※※※