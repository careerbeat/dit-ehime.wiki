# iptablesを利用してNATサーバーを構築
存在しないIPアドレス宛てのパケットをiptablesでnatし、別のIPアドレスで受けとることができるか検証

## 事前準備
|仮想マシン|インターフェイス|
|:---:|:---|
|vm01|eth0：192.168.100.1|
|vm02|eth0：192.168.100.2<br>eth1：192.168.200.2|
|vm03|eth0：192.168.200.3|

## 実習の概要
1. vm01から存在しないIP【 192.168.100.3 】 宛にパケットを送る
1. vm02でNATさせてvm03のIP【 192.168.200.3 】へ届ける<br>
→ vm01からするとIP【 192.168.100.3 】 が存在するように見える（赤線）

実際はvm02を経由してセグメントBにいるvm03へ届いている（青線）

![](http://livedoor.blogimg.jp/raccoonts/imgs/a/a/aa3bda8b.jpg)

# 実行手順

## 1. iptablesをクリア
iptablesに余計な設定があると誤動作の原因になるため。

- 「-F」オプションは指定したチェインを削除する
 - チェインを指定しなかった場合は全てのルールを削除<br>
<br>
- 「-t」オプションはテーブルを指定する
 - デフォルト(指定しない場合)は「filter」テーブルを指定<br>
<br>
```
# iptables クリア
iptables -F
iptables -F -t nat
# iptables 確認
iptables -L
iptables -L -t nat
# iptables 保存
service iptables save
```

## 2. IPフォワードを有効化
仮想マシン vm02 はパケットを転送する必要があるため。

```
# vi /etc/sysctl.conf
# net.ipv4.ip_forward=0
net.ipv4.ip_forward=1   ← 追加
```

## 3. vm01にルーティング追加
### 3-1. vm01から存在しないIP **192.168.100.3** 宛にping
vm01とvm02の両方でtcpdump使い、パケットをキャプチャして確認

- vm01

```
# ping 192.168.100.3
```

- vm02

```
# tcpdump -i any src host 192.168.100.1 -n
```
<br>

|仮想マシン|インターフェイス|
|:---:|:---|
|vm01|192.168.100.1|
|存在しない|192.168.100.3|

それぞれIPを見ると、同一セグメント内であることが分かるので、ゲートウェイなどは経由せず直接通信する。<br>
直接通信するためには相手のMACアドレスを知る必要があるので、<br>
ARPリクエストをブロードキャストへ送信しMACアドレスを探している様子が確認できる

<br>

### 3-2. vm01にスタティックルーティングを追加
存在しないIP 192.168.100.3 へのパケットを無理やりvm02へ送るように設定

- vm01

```
# ip route add 192.168.100.3 via 192.168.100.2 dev eth0
# ip route show
```

再度、vm01から **192.168.100.3** へpingを実行

- vm01

```
# ping 192.168.100.3
```

- vm02

```
# tcpdump -i any src host 192.168.100.1 -n
```

## 4. vm02にDNAT設定を追加
### 4-1. vm02のiptablesにDNATの設定を追加
存在しない宛先IPアドレス **192.168.100.3** をvm03 **192.168.200.3** 変換するため<br>

- vm02

```
# iptables -t nat -A PREROUTING -d 192.168.100.3 -i eth0 -j DNAT --to-destination 192.168.200.3
# iptables -L -n -t nat
```
<br>

### 4-2. 動作確認
再度、vm01から **192.168.100.3** へpingを実行

- vm01

```
# ping 192.168.100.3
```

- vm02

```
# tcpdump -i any src host 192.168.100.1 -n
```

- vm03

```
# tcpdump -i any src host 192.168.100.1 -n
```

## 5. vm02にSNAT(NAPT)設定を追加
vm03から送信元であるvm01へ返信できるようにするため

- vm02

```
# iptables -t nat -A POSTROUTING -o eth1 -s 192.168.100.0/24  -j MASQUERADE
# iptables -L -n -t nat
```
<br>

確認します。

- vm01

```
# ping 192.168.100.3
```

- vm02

```
# tcpdump -i eth0 src host 192.168.100.1 -n
```

- vm03

```
# tcpdump -i any src host 192.168.200.2 -n
```

# 詳細説明

## ステップ1: vm01にルーティングを追加

### Pingの送信<br>
- vm01

```
# ping 192.168.100.3
```

### パケットのキャプチャ<br>
- vm02

```
#tcpdump -i any src host 192.168.100.1 -n
```

-iはインターフェースを指定してキャプチャするオプション。<br>
上記設定では、どのホストからでも192.168.100.1から来たデータをキャプチャして、結果を出力。

### ルーティングテーブルにルートを追加<br>
- vm01

```
ip route add 192.168.100.3 via 192.168.100.2 dev eth0
```

addでネットワークアドレス/サブネットマスクを指定
viaでデフォルトゲートウェイを指定。<br>
デフォルトゲートウェイとしてvm02(192.168.100.2)を設定。
debでNIC名を指定。<br>
NIC名としてeth0を指定。<br>

### ルーティングテーブルの確認<br>
- vm01

```
ip route show
```

192.168.100.3への経路が追加されていることを確認できた。<br>

再び192.168.100.3にPingを送ったら、<br>
tcpdumpでパケットを受け取っていることが確認できた。<br>

## ステップ2 : vm02にDNAT設定を追加

DNAT は、主に内部ネットワークに存在するサーバを外部に公開したいときに使用される。

```
iptables -t nat -A PREROUTING [パケットの指定] -j DNAT --to-destination ipaddr[:port]
```

[パケットの指定] の部分には、パケットを特定するための条件として、フィルタリングのときと同じオプションを指定できる。<br>
--to-destination の後には、ipaddr に変換後の IP アドレスと必要であれば : で区切り port にポート番号を指定できる。<br>
IP アドレスは、192.168.0.1-192.168.0.10 のように範囲を指定することもできる。<br>
また、ポート番号も 30000-31000 のように範囲を指定することができる。

## 課題では・・・。

```
iptables -t nat -A PREROUTING -d 192.168.100.3 -i eth0 -j DNAT --to-destination 192.168.200.3
```

- -d 192.168.100.3<br>
192.168.100.3宛のパケットを指定<br>
<br>

- -i eth0<br>
パケットが入ってくるインターフェイスを指定<br>
<br>

- -j DNAT<br>
条件に合ったときのアクションをDNATに指定<br>
<br>

- --to-destination 192.168.200.3<br>
指定したパケットの宛先 IP アドレス(-d 192.168.100.3)を 192.168.200.3 に変換<br>

## ステップ3 : vm02にSNAT(NAPT)設定を追加

```
# iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

-t nat は NAT のルールを指定するために必要なオプション。<br>
チェインには POSTROUTING を指定<br>
-o eth0 でパケットの出ていくインターフェイスを指定。<br>
ターゲットには -j MASQURADE を指定。<br>
IP マスカレードは、パケットが出ていくインターフェイスの IP アドレスを使用するため送信元の IP アドレスを指定する必要がない。<br>
しかし、外部インターフェイスに固定 IP アドレスが割り振られている場合は、送信元 NAT を使用して以下のように指定してもよい。

```
# iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 192.168.0.3
```

ターゲットの -j SNAT は送信元 NAT の指定。 --to-source オプションでインターフェイスカードに割り振られている IP アドレスを指定する。

### 課題では・・・。

```
# iptables -t nat -A POSTROUTING -o eth1 -s 192.168.100.0/24  -j MASQUERADE
```

- -o eth1 でパケットの出ていくインターフェイスを指定<br>
- -s 192.168.100.0/24で送信元のIPアドレスを指定<br>
- -j MASQUERADE 複数のパケットが1つの外部アドレスを共有

試しに別のipアドレス192.168.0.4をvm1からvm2に送るように設定し、pingを送ったら、無事にpingが返ってくることが確認できた。
