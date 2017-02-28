[{キーワードのアンカーリンク}]()

# {キーワード}
## 概要
- 

## 実践


# df
## 概要
- 

## 実践
```
# df
Filesystem    1K-blocks    Used    Available    Use%    Mounted    on
/dev/sda1     487652       66880   395172       15%     /boot
```

# fdisk
## 概要
- 

## 実践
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