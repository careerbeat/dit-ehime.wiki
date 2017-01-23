# CLI

## Command-Line Basics

### Linuxのシェル選択肢

```
bash
bsh
tcsh
csh
ksh
zsh
```

### シェル使用

#### インターナルコマンドとエクスターナルコマンド

```
~
cd
pwd
/bin/pwd
echo
exec
time
set
exit
pwd
```

#### 便利コマンドを一部紹介

```
タブ
mv
ls
history
Ctrl+r
Ctrl+ s
Ctrl+g
Ctrl+a
Ctrl+e
Ctrl+b
Ctrl+f
Ctrl+←
Ctrl+→
Ctrl+d
Ctrl+k
Ctrl+x+delete
Ctrl+t
Esc+u
Esc+l
Ctrl+X ... Ctrl+E
```

#### SHELLコンフィグ

```
~/.bashrc
~/.profile
/etc/bash.bashrc
/etc/profile
$PATH
```

#### 環境変数

```
$TERM
export
$NNTPSERVER
env
```

#### 情報収集コマンド

```
man
less
info
```

## ストリーム、リダイレクション、パイプ

### ストリームの種類

```
stdin
stdout
stderr
```

### I/Oをリダイレクト

```
>
>>
2>
2>>
&>
<
<<
<>
Ctrl+D
tee
```

例
```
`$ whine 2> /dev/null` (eg)`
`$ someprog << EOF`
`$ someprog | tee output.txt`
`$ tee -a`
```

### プログラム間のパイピング

```
|
```

例
```
`$ hoge | hoge | hoge | hoge [...]`
```

### コマンドラインの生成

```
xargs [options] [command [initial-arguments]]
```

例
```
$ find ./ -name “*~” | xargs -d “\n” rm
$ rm `find ./ -name “*~”`
```

### フィルターでファイル加工

#### ファイル合体コマンド

##### catでファイル合体

```
cat
```

例
```
$ cat first.txt second.txt > combined.txt
```

オプション
```
-E または --show-ends
-n または --number
-b または --number-nonblank
-s または --squeeze-blank
-T または --show-tabs
-v または --show-nonprinting
```

##### joinでフィールドごとのファイル合体

```
join
```

オプション
```
-t {文字}
-i
-o {フォーマット}
```

例
```
$ join listing1.1.txt listing1.2.txt
```

##### pasteで行のマージ

```
paste
```

例
```
$ paste hoge1.txt hoge2.txt
```

#### ファイル変換コマンド

##### expandでタブを空白に置換

```
expand
```

オプション
```
-t 数字 か --tabs=数字
```

##### odでファイルをOctalで閲覧

```
od
```

例
```
$ od hoge2.txt
```

##### sortでファイルのソート

```
sort
```

オプション
```
-f か --ignore-case
-M か --month-sort
-n か --numeric-sort
-r か --reverse
-k フィールド か --key=フィールド
```

例
```
$ sort -k 3 hoge1.txt
```

※sortのmanページを参照

##### splitでファイルを分解

```
split
```

オプション
```
-b サイズ or --bytes=サイズ
-C=サイズ or --line-bytes=サイズ
-l 行番 or --lines=行番
```

例
```
$ split -l 2 hoge1.txt numbers
```

##### trで文字の置換

```
tr [オプション] セット１ [セット２]
```

例
```
$ tr BCJ bc < hoge1.txt
```

ショートカット
```
[:alnum:]
[:upper:]
[:lower:]
[:digit:]
```

※trのmanページを参照

##### unexpandで空白をタブに変換

```
unexpand
```

オプション
```
-t num か --tabs=num
```

##### uniqで重複行を削除

```
uniq
```

例
```
$ sort hoge.txt | uniq
```

#### ファイルフォーマット用コマンド

##### fmtで段落の編集

```
fmt
```

オプション
```
-width か -w width か --width=width
```

##### nlでファイルをナンバリング

```
nl
```

オプション
```
-b スタイル か --body-numbering=スタイル
-h スタイル か --header- numbering=スタイル
-f スタイル か --footer-numbering=スタイル
-d=コード か --section-delimiter=コード
-p か --no-renumber
-n (ln|rn|rz) か --number-format=(ln|rn|rz)
```

スタイルコード
```
t
a
n
pREGEXP
```

例
```
$ nl -b a buggy > numbered-buggy.txt
```

##### prでプリントのためにファイルを準備

```
pr
```

例
```
$ pr myfile.txt
```

オプション
```
-numcols か --columns=カラム数
-d か --double-space
-F か -f か --form-feed
-l 行数 か --length=行数
-h テキスト か --header=テキスト
-t か --omit-header
-o 文字 or --indent=文字
-w 文字 or --width 文字
```

例
```
$ cat -n /etc/profile | pr -d | lpr
$ cat -n /etc/profile | pr -dfl 50 | lpr
```

#### ファイル閲覧コマンド

##### headでファイルの先頭を参照

```
head
```

オプション
```
-c 数 or --bytes=数
-n 数 or --lines=数
```

##### tailでファイルの末尾を参照

```
tail
```

オプション
```
-c/--bytes
-n/--lines
-f か --follow
--pid=pid
```

##### lessでファイルの中身をページ単位に閲覧

```
less
```

例
```
less ファイル名
```

#### ファイル中略コマンド

```
wc
```

##### cutで抜粋

```
cut
```

オプション
```
-b list か --bytes=list
-c list か --characters=list
-f list か --fields=list
-d char か --delim=キャラ か --delimiter=キャラ
-s か --only-delimited
```

例
```
$ ifconfig eth0
$ ifconfig eth0 | grep HWaddr | cut -d “ “ -f 11
```

##### wcでワードカウント

```
wc
```

オプション
```
--lines か -l
--words か -w
--bytes か -c
--chars か -m
--max-line- length か -L
```

例
```
$ wc file.txt
```

### 正規表現

#### 正規表現の基本

```
[]
[2-4]
.
^
*
+
?
|
()
\
```

#### grep

```
grep [オプション] 正規表現 [ファイル]
```

オプション
```
-c か --count
-f file か --file=file
-i か --ignore-case
-r か --recursive
-E か --extended-regexp
```

```
rgrep
egrep
```

例
```
$ grep -r eth0 /etc/*
$ grep eth[01] /etc/*
$ grep -E “(twain\.example\.com|bronto\.pangaea\.edu).*127” /etc/*
# ps ax | grep xterm
```

#### sed

```
sed [オプション] -f スクリプトファイル [変更したいファイル]
sed [オプション] スクリプトテキスト [変更したいファイル]
```

```
=
a\text
i\text
r filename
c\text
s/regexp/replacement
w filename
q
Q
```

例
```
$ sed ‘s/2012/2013/’ cal-2012.txt > cal-2013.txt
```
