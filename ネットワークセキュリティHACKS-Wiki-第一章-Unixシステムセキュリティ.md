# HACK#1 セキュアなマウントポイントの設定
## 概要

- マウントオプションを適切に設定してアクセス制御をする
- 攻撃者によってコンピュータに侵入されてしまった時、その攻撃による被害の拡大を防ぐ

## 実践

以下のコマンドでマウントオプションを設定することができる
<pre>
mount -o マウントオプション マウントするデバイス マウント先ディレクトリ(マウントポイント)
</pre>

| マウントオプション名 | 意味 |
|----|----|
| nodev | デバイスファイルを無効にする |
| noexec | マウントしたファイルシステム上に存在するバイナリの実行を不可能にする |
| nosuid | 「SUID」「SGID」ビットを無効にする |
| ro | 	読み込み専用でマウント |

※SUID、SGIDについてはHACK#2を参照

設定したマウントオプションは以下のコマンドで確認することができる
<pre>
mount
</pre>

### 確認方法

今回は(ro)のマウントオプションを試してみる(読み取り専用)

mountコマンドでマウント状況を確認
<pre>
mount
--------------------------------------------------------
(略)
/dev/sda1 on /boot type ext4 (rw)
--------------------------------------------------------
</pre>

現在は(rw)というマウントオプションが指定されている(読み書き)

実際に読み書きできるかを以下でテストする
<pre>
cd /boot (マウントされているディレクトリに移動)
vi *** (適当なファイルを編集し、保存できることを確認する)
---------------------
xxxxxx^_<8b>^H^@ü<9c>vX^B^C¬[Y<93>ã<r|¦ÿK<87>@<90>àñê°×á<88>µwÃë^Gû
(中略)
:wq (←何のエラーもなく実行できる)
---------------
</pre>

これで書き込みができることを確認したら、今度は実際にマウントオプション「ro」を付与して試してみる

「/dev/sda1」をアンマウント
<pre>
umount /dev/sda1
</pre>

マウントオプションを指定して「/dev/sda1」をマウントし、mountコマンドで確認
<pre>
mount -o ro,nodev,noexec,nosuid /dev/sda1 /boot
mount
--------------------------------------------------------
(略)
/dev/sda1 on /boot type ext4 (r0,noexec,nosuid,nodev)
--------------------------------------------------------
</pre>

これで(ro,noexec,nosuid,nodev)が付与されたのがわかる

実際に読み取り専用になっているか同じ手順で確認してみる
<pre>
cd /boot (マウントされているディレクトリに移動)
vi *** (適当なファイルを編集する)
---------------------
xxxxxx(←追加)^_<8b>^H^@ü<9c>vX^B^C¬[Y<93>ã<r|¦ÿK<87>@<90>àñê°×á<88>µwÃë^Gû
(中略)
:wq (←実行すると以下のエラーメッセージが出る)
E45: 'readonly' option is set (add ! to override)
---------------
</pre>

上記のようにエラーが表示されればマウントオプション「ro」は適切に設定されている
ことになる。

# HACK#2 SUIDおよびSGIDプログラム (未検証)
## 概要

- root権限で実行できてしまう「SUID」「SGID」が付与されたプログラムを発見する
- 悪意を持ったユーザーに簡単にroot権限を与えるべきではないので、調査して適切な権限を付与するため

## 実践
### SUID、SGIDとは？
- SUIDはプログラムをファイル所有者の権限で動作させるパーミッション
- SGIDはプログラムを所有グループの権限で動作させるパーミッション
- SUID、SGIDが設定されたファイルは実行権限が「s」で表示される
 - SUID ex) drwsr-xr-x
 - SGID ex) drwxr-sr-x 
- あくまで、「ファイル所有者として実行する」という意味なので、そもそも実行権限は必要である

### SUID、SGIDの調査
以下コマンドで「SUID」「SGID」の権限が付与されたプログラムを調査できる
<pre>
find / \( -perm -4000 -o -perm -2000 \) -type f -exec ls -la {} \;
</pre>

| オプション名 | 意味 |
|----|----|
| -perm | 検索対象のパーミッションを指定 |
| -4000 | SUIDを指定 |
| -2000 | SGIDを指定 |
| -type | ファイルタイプを指定する (「f」 が通常ファイルタイプを指定) |
| -exec | findコマンドを実行し終わった後に実行させるコマンドを指定できる(複数可)。 「+」 か 「;」で繋げられる |
| {} | 実行結果を返す場所を指定 |
| \ | findコマンドの終了を示す「;」として認識させるために「;」をエスケープさせる |

これで、SUIDとSGIDが付与されているプログラムの一覧を表示することができる

### 確認方法

root権限になり、「/usr/share/」内で以下コマンドを実行する
<pre>
mkdir testSuid (ディレクトリ作成)
cd testSuid (ディレクトリ移動)
vi suid.c (C言語ファイルの作成)
--------------------------------------------------------
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <pwd.h>

int main()
{
    uid_t uid = geteuid();
    struct passwd *pw = getpwuid(uid);
    printf("%d %s\n", uid, pw->pw_name);
    return 0;
}
--------------------------------------------------------
※実行したユーザーがどのユーザーの権限で実行されたかを確認するためのプログラム

gcc suid.c -o hello　(実行バイナリ「hello」にコンパイル)
</pre>

これで準備は整いました。

ちなみにスクリプト(.sh)の場合はセキュリティの関係上、suidを適用することができません。

そのため、実行バイナリで試さなければならないので、C言語を使用します。

では、本当にsuidが適用されているかを確認します。
<pre>
su dojo (root以外になること)
ll hello
--------------------------------------------------------
-rwxr-xr-x 1 root root 6717  2月 21 16:46 2017 hello 
--------------------------------------------------------
※もし実行権限が付与されていない場合は「chmod 0755 hello」で付与する

./hello 
--------------------------------------------------------
500 dojo
--------------------------------------------------------
chmod 4755 hello (root権限で実行すること)
(「chmod u+rwxs,g+rx,o+rx hello」でも可)
./hello 
--------------------------------------------------------
0 root
--------------------------------------------------------
</pre>

suidをセットしたことにより、実行権限が所有者である(root)になっていることがわかる

これで正常にsuidをセットできたので、以下のコマンドで検索してみましょう。
<pre>
find / \( -perm -4000 -o -perm -2000 \) -type f -exec ls -la {} \;
--------------------------------------------------------
-rwsr-xr-x 1 root root 53472 11月 19 00:38 2016 /bin/umount
-rwsr-x--- 1 root fuse 32368  5月 11 16:38 2016 /bin/fusermount
(略)
-rwsr-xr-x 1 root root 6717  2月 21 16:46 2017 /usr/share/testrm/hello
(略)
--------------------------------------------------------
</pre>

また、以下コマンドにより実行型バイナリファイルを検索することができる
<pre>
find / \( -perm -4000 -o -perm -2000 \) -type f -exec file -i {} \; | grep binary
</pre>

※本には以下の通りに記述されているが、バイナリ型のファイルに対して「file」コマンドを打っても結果が何も帰ってこないため、検索できない。
そのため、「file」コマンドにオプション「-i」を付けることで、バイナリ型ファイルの識別ができるようになる。
「find / \( -perm -4000 -o -perm -2000 \) -type f -exec file {} \; | grep ELF」

これを活用して、不適切なsuidが設定されている実行型バイナリファイルがないか調査しましょう。

# HACK#3 書き込みパーミッション設定が甘いディレクトリの捜索
## 概要
- stickyビットが設定されているかを調査して、パーミッション設定が甘いディレクトリを発見する
- stickyビットが設定されていないとすべてのユーザーが書き込み、変更、削除ができてしまうため

## 実践
### stickyビットとは？
- 実際に設定したパーミッションに関係なく、所有者とrootにのみ変更、削除権限を与える
- stickyビットが設定されたディレクトリは実行権限が「t」で表示される
 - ex) drwxrwxrwt root root

### stickyビットの調査

以下コマンドで「グループ」と「その他ユーザー」に書き込み権限があるディレクトリを調査する
<pre>
find / -type d ( -perm -g+w -o -perm -o+w ) -exec ls -lad {} \;
</pre>

| オプション名 | 意味 |
|----|----|
| -g+w | グループの書き込み権限を指定 |
| -o+w | その他ユーザーの書き込み権限を指定 |

以下のコマンドで「グループ」と「その他ユーザ」に書き込み権限があり、stickyビットが設定されていないディレクトリを調査する
<pre>
find / -type d ( -perm -g+w -o -perm -o+w ) -not -perm -a+t -exec ls -lad {} \;
</pre>

書き込み権限があり、stickyビットが設定されてないディレクトリを抽出する

なお、stickyビットはファイルに設定しても意味がないので、検索する場合はディレクトリを対象にすること

以下コマンドで「グループ」と「その他ユーザー」に書き込み権限があるディレクトリを調査する

<pre>
find / -type d ( -perm -g+w -o -perm -o+w ) -exec ls -lad {} \;
</pre>

| オプション名 | 意味 |
|------|-------|
| -g+w | グループの書き込み権限を指定 |
| -o+w | その他ユーザーの書き込み権限を指定 |

以下のコマンドで「グループ」と「その他ユーザ」に書き込み権限があり、stickyビットが設定されていないディレクトリを調査する
<pre>
find / -type d ( -perm -g+w -o -perm -o+w ) -not -perm -a+t -exec ls -lad {} \;
</pre>

| オプション名 | 意味 |
|------|-------|
| -not | 後ろに続く条件式を否定する(反転させる) |
| -a+t | 全てのユーザーのstickyビットを指定 |

「-not -prem -a+t」 を追加したことにより、最初のコマンドにstickyビットが設定されていないという条件が追加される。

これにより、書き込み権限があるにも関わらず、stickyビットが設定されていないディレクトリを抽出することができる

### 確認方法

root権限になり、「/usr/share/」内で以下コマンドを実行する
<pre>
mkdir stickytest
chmod 777 stickytest
cd stickytest
touch test1
touch test2
chmod 777 test*
</pre>

これでstickyビットをテストするための環境が整いました。

まずは所有者(root)以外のユーザーになって、今の状態でtest1が削除できることを確認しましょう。
<pre>
su {root以外}
rm test1
</pre>

何もエラーが出ず、削除できればOK

次にstickyビットを設定して、所有者(root)以外のユーザーでは削除できないことを確認しましょう。
<pre>
exit (ログアウトしてrootに戻る)
chmod 1777 /usr/share/stickytest (stickyビットの設定)
</pre>

chmodで「1000」か「-a+t」と指定すればstickyビットを設定することができます。

では実際に正しく設定されているか試してみましょう。
<pre>
su {root以外}
rm test2
</pre>

test2は書き込み権限あるにも関わらず、削除が行えなくなっていると思います。

これで適切にstickyビットが設定されていることが確認できました。

では、findコマンドで確認しましょう。
<pre>
find / -type d \( -perm -g+w -o -perm -o+w \) -exec ls -lad {} \;
</pre>

このコマンドは「書き込み権限が付与されているディレクトリ」を抽出するので、「stickytest」は検索にヒットします。

<pre>
find / -type d \( -perm -g+w -o -perm -o+w \) -not -perm -a+t -exec ls -lad {} \;
</pre>

このコマンドは「書き込み権限が付与されているが、stickyビットが付与されていないディレクトリ」を抽出するので、「stickytest」は検索にヒットしないはずです。

これを活用して、stickyビットが設定されていないパーミッション設定が甘いディレクトリを検索して対処しましょう。

# HACK#4 POSIX ACL(Access Control  List)で柔軟な権限を設定
## 概要
- Unix系OS標準のファイルシステムへのアクセス制御機能に代えて、ACLを利用してファイルやディレクトリへのアクセス制御を行う
- 標準のファイルシステムでは「所有者」、「グループ」、「その他」の3種類でしかアクセス制御できない
- ACLを用いて特定のユーザーやグループに対して柔軟なルールでアクセス制御する

## 実践
### デフォルトACLとは？
- ディレクトリに対して設定できるディレクトリ下のファイルやサブディレクトリの初期ACL

### ACLマスクとは？
- 所有者以外のすべてのユーザーとグループに許可される最大のパーミッション
- このマスクの設定によって、強制的に事前に設定済みの権限が与えられる

### ACLの有効化
ACLは下記コマンドでファイルシステムをマウントする時にマウントオプションとして設定して有効化する
<pre>
mount -o acl マウントするデバイス マウント先ディレクトリ
</pre>
CentOS6では、OSインストール時に設定されたデバイスかつext4を利用中であればACLが有効化されている

新しく接続したデバイスに自動でACLを設定したい場合は下記コマンドを実行する(デフォルトマウントオプションへの追加)
<pre>
tune2fs -o acl デバイス
</pre>

### ACLの管理
ACL変更・削除には下記のようなsetfaclコマンドを用いる
<pre>
setfacl -m u:ユーザー名:モード(rwx),g:グループ名:モード,o:モード 対象
</pre>
左からユーザー、グループ、その他のACLを設定していて、それらは全て記述する必要はない

また、ユーザー名やグループ名も省略可能である

また、-mオプションの後を「d:」から始めると、デフォルトACLが設定できる

さらに、-mオプションの後に「m:モード」を記述すると、ACLマスクが設定できる

ACLの設定確認には下記のようなgetfaclコマンドを用いる
<pre>
getfacl -m 対象
</pre>

### 確認方法

acl はマウントオプションとして指定する

まずはmountコマンドでマウント状況を確認
<pre>
mount
--------------------------------------------------------
(略)
/dev/sda1 on /boot type ext4 (rw)
--------------------------------------------------------
</pre>

では実際にaclを付与してみる。

マウントオプション「acl」を指定してマウントし、mountコマンドで確認
<pre>
mount -o acl /dev/sda1 /boot
mount
--------------------------------------------------------
(略)
/dev/sda1 on /boot type ext4 (rw,acl)
--------------------------------------------------------
</pre>

マウントオプションの所に(acl)が表示されればOK。

これでマウントされたディレクトリ内では自動でアクセス権限が付与される。

では試しにaclを設定してみましょう。
<pre>
cd /boot
touch test
ll test
--------------------------------------------------------
-rw-r--r-- 1 root root 0  2月 21 14:09 2017 test
--------------------------------------------------------
setfacl -m u:dojo:rwx,g::---,o:--- test
ll test
--------------------------------------------------------
-rwxrwx---+ 1 root root 14  2月 21 14:20 2017 test
--------------------------------------------------------
</pre>

権限の最後尾に「+」があると思います。これでaclを設定することができました。

上記のコマンドで行ったaclの設定はユーザー「dojo」に権限「rwx」を付与するという設定です。

aclの設定は以下で確認できます。
<pre>
getfacl test
--------------------------------------------------------
# file: test
# owner: root
# group: root
user::rwx
user:dojo:rwx
group::---
mask::rwx
other::---
--------------------------------------------------------
</pre>

では実際に確認してみましょう。

<pre>
su {root,dojo以外}
vi test
--------------------------------------------------------
"test" [認可がありません]
--------------------------------------------------------
exit
su dojo
vi test (正常に開くことができ、書き込み保存ができる)
</pre>

これで「dojo」にだけ「rwx」を付与するということが確認できました。

今度はディレクトリのaclの設定をします。
<pre>
mkdir acltest
setfacl -m d:u:sfs:rwx,g::---,o:--- acltest
</pre>

aclの確認方法もファイルと同様、getfaclで確認できます
<pre>
getfacl acltest
--------------------------------------------------------
# file: acltest
# owner: root
# group: root
user::rwx
group::---
other::---
default:user::rwx
default:user:sfs:rwx
default:group::---
default:mask::rwx
default:other::---
--------------------------------------------------------
</pre>

これにより、ディレクトリ「acltest」内で自動的に作成されるファイルは自動的に「acltest」のdefaultのaclが設定されますが、注意すべき点があります。
<pre>
cd acltest
touch test
getfacl test
--------------------------------------------------------
# file: test
# owner: root
# group: root
user::rw-
user:sfs:rwx			#effective:rw-
group::---
mask::rw-
other::---
--------------------------------------------------------
su {root,sfs以外}
vi test
--------------------------------------------------------
"test" [認可がありません]
--------------------------------------------------------
exit
su sfs
vi test
--------------------------------------------------------
"test" [認可がありません]
--------------------------------------------------------
</pre>

上記のようにaclが適用されているはずなのですが権限がないと言われてしまいます。

実は、上記の設定はあくまで「デフォルト」のaclを設定しただけで、「acltest」自体にはaclが設定されていません。

なので、「acltest」自体にもaclを設定する必要があるので、注意しましょう。
<pre>
setfacl -m u:sfs:rwx,g::---,o:--- acltest
getfacl acltest
--------------------------------------------------------
# file: acltest/
# owner: root
# group: root
user::rwx
user:sfs:rwx (←acltest自体に権限が付与された)
group::---
mask::rwx
other::---
default:user::rwx
default:user:sfs:rwx
default:group::---
default:mask::rwx
default:other::---
--------------------------------------------------------
</pre>

これにより、「acltest」内のtestファイルを「sfs」ユーザーが書き換えられるようになっていると思います。

このようにして、aclの設定を行い、ファイルやディレクトリのアクセス制御をきちんと設定していきましょう。

ちなみに、マウント時にデフォルトでaclが設定されるようにすることができます。
<pre>
tune2fs -o acl デバイス名
</pre>

これにより、指定したデバイス名は自動でaclが設定されるようになるので、マウントしてで試してみましょう。

また、デフォルトでaclが設定されているかを以下で確認することができます。
<pre>
tune2fs -l デバイス名
--------------------------------------------------------
tune2fs 1.41.12 (17-May-2010)
Filesystem volume name:   <none>
Last mounted on:          /boot
Filesystem UUID:          8a70af10-d21d-4fce-9b0e-1bdd8f84b4a3
Filesystem magic number:  0xEF53
Filesystem revision #:    1 (dynamic)
Filesystem features:      has_journal ext_attr resize_inode dir_index filetype needs_recovery extent flex_bg sparse_super huge_file uninit_bg dir_nlink extra_isize
Filesystem flags:         signed_directory_hash 
Default mount options:    user_xattr acl  (←ここ)
Filesystem state:         clean
Errors behavior:          Continue
Filesystem OS type:       Linux
Inode count:              128016
Block count:              512000
Reserved block count:     25600
Free blocks:              420722
Free inodes:              127970
First block:              1
Block size:               1024
Fragment size:            1024
Reserved GDT blocks:      256
Blocks per group:         8192
Fragments per group:      8192
Inodes per group:         2032
Inode blocks per group:   254
Flex block group size:    16
Filesystem created:       Thu Feb 16 20:31:04 2017
Last mount time:          Tue Feb 21 14:15:56 2017
Last write time:          Tue Feb 21 14:15:56 2017
Mount count:              21
Maximum mount count:      -1
Last checked:             Thu Feb 16 20:31:04 2017
Check interval:           0 (<none>)
Lifetime writes:          88 MB
Reserved blocks uid:      0 (user root)
Reserved blocks gid:      0 (group root)
First inode:              11
Inode size:	          128
Journal inode:            8
Default directory hash:   half_md4
Directory Hash Seed:      4342a120-53aa-4c0e-b111-52a4f4b59265
Journal backup:           inode blocks
--------------------------------------------------------
</pre>

# HACK#5 ログの改ざん防止
## 概要
- ファイルやディレクトリに拡張属性(追加のみ許可など)を設定してログが改ざんされるのを防ぐ
- 攻撃者が残した痕跡(ログなど)を故意に消せないようにするため

## 実践
拡張属性が設定されているかどうかは下記のlsattrコマンドを実行する
<pre>
lsattr 対象
</pre>

拡張属性を設定するには下記のchattrコマンドを実行する
<pre>
charttr +拡張属性 対象
</pre>

下記表は拡張属性の例である

| 拡張属性 | 意味 |
|----|----|
| a | 追加のみ許可 |
| i | 変更禁止 |
| u | 削除禁止 |

ただし、root権限が奪われると拡張属性の前の「+」を「-」に変えることで簡単に削除できてしまう

そこで、rootの権限を制限する(属性の変更を禁止する)ためにcapability機能を用いる

capabilityの設定変更にはlcapなどのユーティリティツールを用いると良い

### 確認方法

適当なファイルを作成して「追加のみ許可」属性を設定します。
<pre>
touch chattrtest
chattr +a chattrtest
</pre>

これで設定することができました。

では実際にその属性が適用されているか確認してみましょう
<pre>
echo "This is test" > chattrtest
--------------------------------------------------------
bash: chattrtest: 許可されていない操作です
--------------------------------------------------------
</pre>

「chattrtest」を上書きに失敗しました。

では今度は追記してみましょう。
<pre>
echo "This is test" >> chattrtest
cat chattrtest
--------------------------------------------------------
This is test
--------------------------------------------------------
</pre>

追記は成功したので、これで正常に「追加のみ許可」属性を設定することができました。

# HACK#6 管理権限の分担化
## 概要
- sudoコマンドを実行できるユーザーを制限して、様々なシステムコマンドへのアクセス許可を精密に行う
- デフォルトの全ユーザーに無期限のroot権限を持たせる設定では、攻撃されたときに無制限の操作を許してしまう

## 実践
sudoコマンドを実行できるユーザーを制限するためには/usr/sbin/visudoコマンドを実行して設定ファイルに下記のように記述する
<pre>
ユーザー名 ホスト名=(実際のユーザー名) コマンド
</pre>

上記の記述で()内のユーザーが先頭で記述したユーザーとしてコマンドを実行できるようになる

ユーザー名の代わりにグループ名を指定する場合は先頭に「%」をつける

コマンドの前に「NOPASSWD:」フラグを記述しておくと、パスワード要求がなくなる

### 確認方法

sudoの権限はデフォルトで以下の通りとなっている
<pre>
visudo
--------------------------------------------------------
# Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
--------------------------------------------------------
</pre>

この設定は「rootが全てのコマンドをsudo（root権限）で実行できる」という設定になっています。

そのため、その他のユーザーは現在sudoコマンドが使えない状況になっていると思います。
<pre>
su dojo
sudo yum install nmap
--------------------------------------------------------
[sudo] password for dojo: (←正しいパスワードの入力)
dojo は sudoers ファイル内にありません。この事象は記録・報告されます。
--------------------------------------------------------
</pre>

このように正しいパスワードを入力しても、実行することはできません。

dojoに管理者権限で実行することを許可した場合は以下のようにして追加します。
<pre>
visudo
--------------------------------------------------------
# Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
dojo    ALL=(ALL)       ALL
--------------------------------------------------------
su dojo
sudo yum install nmap
--------------------------------------------------------
[sudo] password for dojo: (←正しいパスワードの入力)
読み込んだプラグイン:fastestmirror, refresh-packagekit, security
インストール処理の設定をしています
Loading mirror speeds from cached hostfile
 * base: centos.usonyx.net
 * extras: centos.usonyx.net
 * updates: centos.usonyx.net
パッケージ 2:nmap-5.51-4.el6.x86_64 はインストール済みか最新バージョンです
何もしません
--------------------------------------------------------
</pre>

このようにユーザー「dojo」で管理者権限で実行することができていると思います。

ただし、これではユーザー「dojo」は全てのコマンドを管理者権限で実行できてしまいます。管理者権限で実行させたいコマンドのみに絞りたい場合は以下のように記述します。
<pre>
visudo
--------------------------------------------------------
# Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
dojo    ALL=(ALL)       /usr/bin/yum,/sbin/shutdown
--------------------------------------------------------
</pre>

これにより、ユーザー「dojo」はコマンド「yum」と「shutdown」のみ管理者権限で実行できるようになります。

また、以下のようにすることで実行するホストを制限したり、実行権限を指定できる
<pre>
visudo
--------------------------------------------------------
# Allow root to run any commands anywhere
root    ALL=(ALL)       ALL
dojo    dojo.local=(sfs)       /usr/bin/yum,/sbin/shutdown
--------------------------------------------------------
</pre>

# HACK#7 暗号シグネチャの自動検証
## 概要
- ソフトウェアの完全性(データが全て揃っていて欠損や不整合がないこと)を検証してインストールする
- トロイが埋め込まれたソフトウェア(マルウェア)が増加しており、インストール前の確認が重要

## 実践

※現在はyumコマンドが自動でインストールするソフトウェアのシグネチャを検証するので導入する必要はありません。

# HACK#8 ネットワークサービスチェック
## 概要
- 不要なサービスやバックドア(攻撃者が自分で侵入のために入口として開けるポート)が起動していないか調査する
- 不要なポートが開いているとそこから攻撃者が侵入を試みようとしてしまうため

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

# HACK#9 サービスのネットワーク利用を制御
## 概要
- あるサービスに特定のネットワークインタフェースだけをリスンさせる
- 必要以上のポートが開いていると攻撃対象領域を広げてしまう

## 実践
### Apacheで特定のインタフェースのみをリスンさせる場合
/etc/httpd/conf/httpd.confに下記のようなListenディレクティブを記述する

ここでディレクティブは命令やコマンドを意味する

<pre>
Listen IPアドレス:ポート番号
</pre>

上記のように記述することで、指定したIPアドレスのインタフェースの該当ポートをリスンさせる

また、バーチャルホストを利用する場合は下記のように記述する

<pre>
<VirtualHost IPアドレス>
…
</VirtualHost>
</pre>

### MySQLでTCPソケットをリスンさせない場合
MySQLとApacheが連携したシステムの場合、MySQLとApacheはネットワークを介さずに通信を行うためTCPソケットをリスンする必要がない

そこで、/etc/my.cnfの[mysqld]に下記のような記述を追加してドメインソケットを使用した通信を禁止する

<pre>
[mysqld]
skip-networking
</pre>

### XサーバがデフォルトでリスンしているTCPの6000番ポートを閉鎖する
X Window Systemは使用者が直接操作するサーバ(Xサーバ)とリモートで動作するクライアント(Xクライアント)で構成される

XサーバがイベントをXクライアントに伝えて、Xクライアントはディスプレイへの描画命令をXサーバに伝える

上記のやりとりをTCPの6000番ポートを使用して行うが、SSHのXフォワーディング機能によりSSHトンネルを使用して通信ができる

SSHトンネルを使用した通信だとTCPの6000番ポートが必要なくなるため、下記コマンドでXを起動する際にポートを開かないように設定できる

<pre>
startx -- -nolisten tcp
</pre>

# HACK#10 サンドボックスによる実行環境の制限
## 概要
- サービスをサンドボックス環境上で動作させることで、そのサービスが侵入を受けた場合にシステム全体へ影響が及ぶことを防ぐ
- 最新のパッチが適用されていてもコンピュータへの侵入は完全に防げない(新しい攻撃手法は対策前に流通する)

## 実践
CentOSではchrootを使うことでサンドボックス環境が構築できる

chrootはあるプロセスとその子プロセスのルートディレクトリを変更してコンピュータとサンドボックス環境を隔離する

chrootによるサンドボックス環境の構築

サンドボックスのルートディレクトリ及びサブディレクトリ(binなど)を作成する

実環境からサブディレクトリへ必要なディレクトリ及びファイルをコピーする

サンドボックス環境下でコマンドを実行するには下記のようにchrootコマンドを実行する(ルートディレクトリの変更)

chroot サンドボックス環境のルートディレクトリ コマンドへのパス
コマンドが実行できなかった場合は、lddコマンドで必要なライブラリを確認してサンドボックス環境にコピーする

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

# HACK#11 ProFTPDの認証にMySQLを利用
## 概要
- ProFTPDの認証情報をデータベース上に記録して、それを用いてProFTPDの認証を行う
- 通常のUnix認証だとユーザーにとって不要な機能まで提供されてしまう

## 実践
ProFTPDはモジュールに対応しているので機能の追加が容易である

mod_sqlというモジュールはProFTPDの認証にSQLデータベースを使えるようにする

### 手順の概要

1. ProFTPDのビルド時にmod_sqlを一緒にビルドしてインストールする(DB認証の有効化)

1. FTP専用のLinuxアカウントを作成する(このアカウントをMySQLに登録したユーザーと結びつける)

1. ProFTPD用データベースとそこへのアクセスに用いるdbユーザを作成する

1. 先ほど作成したデータベースにユーザー管理用とグループ管理用のテーブルを作成する

1. /usr/local/etc/proftpd.confに認証にMySQLを利用するための設定を記述する

1. 先ほど作成したテーブルにユーザーデータとグループデータをそれぞれ登録する(ここでFTP専用のLinuxアカウントのUID、GIDを指定することでMySQLに登録したユーザーが実ユーザーと結びつけられる)

1. 最後にFTPユーザー用のホームディレクトリ(所有者、グループはFTP専用のLinuxアカウントのもの)を作成してProFTPDを起動するとデータベースに登録したユーザーでログインができる

現在のところ、テキストのようにデータベースに暗号化したパスワードを登録して、ProFTPDの設定で暗号したパスワード認証を用いるようにしても正常に認証されない(2/21)

そのため上記は暗号していないパスワード認証の手順になっている

# HACK#12 スタックへの攻撃防止
## 概要
- ProPoliceやLibSafeを用いてバッファオーバーフロー攻撃を防ぐ
- バッファオーバーフロー攻撃が行われると、スタックが上書きされてプログラムが誤動作したりする

## 実践
### 「ProPolice」とは？
- IBM社が開発したバッファーオーバーフロー攻撃に対策するため、コンパイラに適用するパッチのこと
- それが適用されコンパイラでコンパイルすることでバッファーオーバーフロー攻撃に強いコードが生成される

###「LibSafe」とは？
- 基本的なライブラリに，バッファーオーバーフローを抑制する機能を加える共有ライブラリのこと
- 実行時にバッファーオーバーフロー攻撃の可能性がある関数を安全なものに置き換える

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

# HACK#13 コマンドバイナリの改ざんに備える
## 概要
- BusyBoxを利用して汚染されたコマンドバイナリの利用を防ぐ
- コマンドバイナリは悪意を持ったユーザーによって改ざんされる可能性がある

## 実践

1. busyboxをダウンロード
2. 「busybox-1.4.1.tar.bz2」を解凍
3. 「busybox-1.4.1.tar」を展開
4. 「busybox-1.4.1」のフォルダーに移動
```
# cd ~
# wget https://busybox.net/downloads/busybox-1.4.1.tar.bz2
# bunzip2 busybox-1.4.1.tar.bz2
# tar xvf busybox-1.4.1.tar
# cd busybox-1.4.1
```

5. make menuconfigでメニュー画面からBusyBoxの設定を行える
 > デフォルトで良い場合はしなくてよい
 > デフォルトのコマンドはhalt, mesg, poweroff, reboot, start-top-deamon, tr, watchdogの7つ
 > 今回は
 > 「Coreutils」からls,cat
 > 「Process Utilities」からps,top

を選択

6. コンパイルする
```
$ make
```
7. 指定したディレクトリにBusyBoxをインストールする
```
$ make CONFIG_PREFIX=ディレクトリ install
```
8. カレントディレクトリ上の「_install」ディレクトリにBusyBoxをインストールする
```
$ make install
```
9. busyboxのlsコマンドを実行する
```
$ busybox ls
```
10. 「/bin/ls」を削除し、コマンドを使えないようにする
```
$ rm /bin/ls
```
11. lsコマンドが削除されても「busybox」のlsコマンドが実行できることを確認
```
$ busybox ls
```

# HACK#14 Systraceによるシステムコールの制限
## 概要
- 
- 

## 実践

# HACK#15 Systraceポリシーの自動生成
## 概要
- 
- 

## 実践

# HACK#16 PAMによるログイン制御
## 概要
- PAM(Pluggable Authentication Modules)を用いて特定条件の元でログイン制限を行う
- 通常のUNIX認証ではログインユーザーの権限を制限する方法が限られており、柔軟に設定できない

## 実践


# HACK#17 SCPとSFTPのユーザーを制限する
## 概要
- SCPやSFTPを用いてFTPサーバーを立ち上げずにファイル転送サービスを提供する
- FTPはすべての通信内容を暗号化せずに転送するなどのセキュリティ上の脆弱性がある

## 実践

# HACK#18 ワンタイムパスワードによる認証を行う
## 概要
- サーバへの信用できないコンピュータからのアクセスのリスクをワンタイムパスワードを用いた認証で軽減する
- サーバーへのアクセスに信用できないコンピュータからのアクセスを全て遮断するのは不可能

## 実践

# HACK#19 制限シェルの利用
## 概要
- 制限シェルを用いてユーザーがアクセスできるディレクトリを制限する
- 無制限のシェルだとユーザー自身に悪意がなくとも誤ったコマンド実行でシステム全体に悪影響が及ぶ可能性がある
- サンドボックス環境でもユーザーの権限を制限できるが、ユーザごとにサンドボックス環境を構築しなければならない

## 実践

# HACK#20 ユーザーやグループへのリソース制限
## 概要
- ユーザーやグループへのリソース割り当てを適切に行って、システムの性能が過度に低下するのを防ぐ
- 悪意の有無に関わらず、メモリやCPU時間などのリソースをまったく気にせずに使っていると、システムの性能が過度に低下

## 実践

# HACK#21 システムのアップデートの自動化
## 概要
- 
- 

## 実践