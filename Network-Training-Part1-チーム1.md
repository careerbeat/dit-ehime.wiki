## 1. routeに追加する方法

### 1-1. HOST2に対してIPフォワードのための設定

#### ①/proc/sys/net/ipv4/ip_forward

以下を実行して確認する。
```
# echo 1 >/proc/sys/net/ipv4/ip_forward
# cat /proc/sys/net/ipv4/ip_forward
1
```
再起動しても元に戻らないように、以下を/etc/rc.d/rc.localファイルに書き加える。
```
echo 1 >/proc/sys/net/ipv4/ip_forward
```

#### ②/etc/sysconfig/network

/etc/sysconfig/networkファイルに以下の3行を書き加える。
```
FORWARD_IPV4=yes
GATEWAY=
VATEWAYDEV=
```

#### ③/etc/sysctl.conf

/etc/sysctl.confファイルを以下のように書き換える。

```
net.ipv4.ip_forward = 1
```

#### ④再起動

再起動する。

### 1-2. HOST1とHOST3を繋ぐ

#### ①HOST1の設定
ルーティングを追加する。
「route」または「netstat -nr」でルーティングテーブルを表示して追加されていることを確認する。
```
# route add default gw 192.168.1.200
# netstat -nr
# route
```

#### ②HOST2の設定
HOST1同様に設定を行う。
```
# route add default gw 192.168.2.200
# netstat -nr
# route
```

### 1-3. 動作確認
以下の手順で接続できることを確認する。

①HOST1で以下を実行。
```
# traceroute 192.168.2.100
```
②経路に「192.168.1.200」が表示されることを確認。

③HOST3で以下を実行。
```
# traceroute 192.168.1.100
```
④経路に「192.168.2.200」が表示されることを確認。

⑤双方ともに表示が確認できれば通信成功。

## 2. 用語説明

# Linuxをルーターにする
データ転送時に中継地点となるLinuxが **IPフォワード** を利用できる状態にする。

## IPフォワード
自分宛てではないデータを受け取った時に、そのデータを他のホストへ送り出す仕組み。

## ルーティング
データを送り出すときに、どの経路を選択すればいいか示す機能。

「IPフォワード」と「ルーティング」は似ている機能のため間違えないように。

# IPフォワードをオンにする

## 一時的に設定
/proc/sys/net/ipv4/ip_forwardファイルに「１」を書き込む<br>
`# echo 1 > /proc/sys/net/ipv4/ip_forward`

- /proc/sys/net/ipv4/ip_forwardファイルの設定値
  - 1：IPフォワード有効
  - 0：IPフォワード無効(デフォルト値)

上記設定は再起動すると元に戻るため、<br>
/etc/rc.d/rc.localファイルへ下記コマンドを追記する<br>
`echo 1 > /proc/sys/net/ipv4/ip_forward`<br>
<br>
/etc/rc.d/rc.localファイルは自動実行されるスクリプトファイルであるため、<br>上記のコマンドが自動で実行されるようにしただけである。

## 恒久的に設定
起動時に設定が読み込まれる下記ファイルに設定を行う
- /etc/sysconfig/network
  - 下記以外のユーザーの標準設定ファイル
  - `FORWARD_IPV4=yes`を追記
- /etc/sysctl.conf
  - Red Hat Linux 6.2以降のバージョンならこのファイルを見るようになっている
  - `net.ipv4.ip_forward`の値を「1」に変更する

# DNAT / SNAT

## NAT
IPアドレスを変換する技術

## DNAT
natテーブルのPREROUTINGチェインに設定する<br>
送信先アドレスを変換する

## SNAT
natテーブルのPOSTROUTINGチェインに設定する<br>
送信元アドレスを変換する

# IPマスカレード
1つのグローバルIPアドレスと複数のプライベートIPアドレスを紐付けて変換する **アドレス変換（NAT）の一種**。

# iptables - テーブル
パケットフィルタリング専用の filter テーブルと、 <br>NAT/マスカレード専用の nat テーブルの２つに分類される

## パケットフィルタリング
パケットのヘッダー部分を見て、 **設定した条件**（送信元IPアドレスや宛先IPアドレス、ポート番号など）**と一致するかどうかを判定して、**<br>
**一致する場合は設定したアクション**（転送、破棄、アドレス書き換えなど）を行うもの

## アドレス変換
パケットのヘッダー部分を見て、**設定した条件と一致するかどうかを判定し、**<br>
**一致する場合はヘッダーのIPアドレスやポート番号を書き換える** ものである。

## filterテーブル
- 使用できるチェイン
  - **FORWARD**	フォワードするパケット
  - **INPUT**	入力（受信）パケット
  - **OUTPUT**	出力（送信）パケット

## natテーブル
- 使用できるチェイン
  - **PREROUTING**	送信時に変換するチェイン
  - **POSTROUTING**	受信時を変換するチェイン
  - **OUTPUT**	出力（送信）パケット

# パラメータの説明
藤中さんの解説で出てきた下記コマンドをちょっと説明<br>
`# iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24  -j MASQUERADE`

|パラメータ|説明|
|:---:|---|
|-t<br>(--table)|テーブル名を指定|
|-A<br>(--append)|ルールを追加|
|-o<br>(--out-interface)|パケットが出ていくインターフェイス|
|-s<br>(--source)|送信元のアドレス|
|-j<br>(--jump)|条件に合ったときのアクション|

アクションにMASQUERADEを指定しているので、natテーブルを指定しないといけません。<br>
後は表に書かれた通りです