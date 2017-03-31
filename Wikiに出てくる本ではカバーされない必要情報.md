[{キーワードのアンカーリンク}]()

[netstatコマンド](https://github.com/careerbeat/dit-ehime/wiki/Wiki%E3%81%AB%E5%87%BA%E3%81%A6%E3%81%8F%E3%82%8B%E6%9C%AC%E3%81%A7%E3%81%AF%E3%82%AB%E3%83%90%E3%83%BC%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1#netstat%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)

[lsofコマンド](https://github.com/careerbeat/dit-ehime/wiki/Wiki%E3%81%AB%E5%87%BA%E3%81%A6%E3%81%8F%E3%82%8B%E6%9C%AC%E3%81%A7%E3%81%AF%E3%82%AB%E3%83%90%E3%83%BC%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1#lsof%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)

[sockstatコマンド](https://github.com/careerbeat/dit-ehime/wiki/Wiki%E3%81%AB%E5%87%BA%E3%81%A6%E3%81%8F%E3%82%8B%E6%9C%AC%E3%81%A7%E3%81%AF%E3%82%AB%E3%83%90%E3%83%BC%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1#sockstat%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)

[dfコマンド](https://github.com/careerbeat/dit-ehime/wiki/Wiki%E3%81%AB%E5%87%BA%E3%81%A6%E3%81%8F%E3%82%8B%E6%9C%AC%E3%81%A7%E3%81%AF%E3%82%AB%E3%83%90%E3%83%BC%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1#df%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)

[fdiskコマンド](https://github.com/careerbeat/dit-ehime/wiki/Wiki%E3%81%AB%E5%87%BA%E3%81%A6%E3%81%8F%E3%82%8B%E6%9C%AC%E3%81%A7%E3%81%AF%E3%82%AB%E3%83%90%E3%83%BC%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1#fdisk%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)

[Sendmail設定](https://github.com/careerbeat/dit-ehime/wiki/Wiki%E3%81%AB%E5%87%BA%E3%81%A6%E3%81%8F%E3%82%8B%E6%9C%AC%E3%81%A7%E3%81%AF%E3%82%AB%E3%83%90%E3%83%BC%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1#sendmail%E8%A8%AD%E5%AE%9A)

# {キーワード}
### 概要
- 

### 実践

# netstatコマンド
### 概要
- 

### 実践

# lsofコマンド
### 概要
- 

### 実践

# sockstatコマンド
### 概要
- 

### 実践

# dfコマンド
### 概要
- 

### 実践
```
# df
Filesystem    1K-blocks    Used    Available    Use%    Mounted    on
/dev/sda1     487652       66880   395172       15%     /boot
```

# fdiskコマンド
### 概要
- 

### 実践
```
# fdisk -l
ディスク /dev/sda: 8589 MB, 8589934592 バイト
ヘッド 255, セクタ 63, シリンダ 1044
Units = シリンダ数 of 16065 * 512 = 8225280 バイト
セクタサイズ (論理 / 物理): 512 バイト / 512 バイト
I/O size (minimum/optimal): 512 bytes / 512 bytes
ディスク識別子: 0x000cb5de

デバイス     ブート      始点        終点     ブロック   Id  システム
/dev/sda1   *           1          64      512000   83  Linux
パーティション 1 は、シリンダ境界で終わっていません。
/dev/sda2              64        1045     7875584   8e  Linux LVM
```

# Sendmail設定
### 概要
- メールを送信するときに使用するプロトコルである、SMTPの認証機能を有効にします。
- デフォルトではループバックアドレスからのアドレスのみ有効にしていますが、<br>
他のネットワークインタフェースのアドレスからのアクセスを許可できるようにするためにこの設定を無効にします。

```
# cd /etc/mail
# vim sendmail.mc
...
＜変更前＞
dnl TRUST_AUTH_MECH(`EXTERNAL DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')dnl
dnl define(`confAUTH_MECHANISMS', `EXTERNAL GSSAPI DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')

↓ 先頭のdnlを外します

＜変更後＞
TRUST_AUTH_MECH(`EXTERNAL DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')dnl
define(`confAUTH_MECHANISMS', `EXTERNAL GSSAPI DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')
...

...
＜変更前＞
DAEMON_OPTIONS(`Port=smtp,Addr=127.0.0.1, Name=MTA')dnl

↓ 先頭にdnlをつけます

＜変更後＞
dnl DAEMON_OPTIONS(`Port=smtp,Addr=127.0.0.1, Name=MTA')dnl
```