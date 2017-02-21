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

1. HOST1で以下を実行。
```
# traceroute 192.168.2.100
```
2. 経路に「192.168.1.200」が表示されることを確認。
3. HOST3で以下を実行。
```
# traceroute 192.168.1.100
```
4. 経路に「192.168.2.200」が表示されることを確認。
5. 双方ともに表示が確認できれば通信成功。