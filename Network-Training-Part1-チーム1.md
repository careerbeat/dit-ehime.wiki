## 1. routeに追加する方法

#### 1-1. HOST2に対してIPフォワードのための設定

##### ①/proc/sys/net/ipv4/ip_forward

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

##### ②/etc/sysconfig/network

/etc/sysconfig/networkファイルに以下の3行を書き加える。
```
FORWARD_IPV4=yes
GATEWAY=
VATEWAYDEV=
```

##### ③/etc/sysctl.conf

/etc/sysctl.confファイルを以下のように書き換える。

```
net.ipv4.ip_forward = 1
```

##### ④再起動

再起動する。

#### 1-2. HOSTとHOST3を繋ぐ

##### HOST1の設定
ルーティングを追加する。
「route」または「netstat -nr」でルーティングテーブルを表示して追加されていることを確認する。
```
# route add -net 192.168.2.0 netmask 255.255.255.0 eth0
# netstat -nr
# route
```

##### HOST2の設定
HOST1同様に設定を行う。
```
# route add -net 192.168.1.0 netmask 255.255.255.0 eth0
# netstat -nr
# route
```

#### 1-3. 動作確認
以下の手順で接続できることを確認する。

1. HOST1で「tcpdump」を実行して待機
2. HOST3で以下を実行
```
# ping 192.168.1.100
```
3. HOST1側のコンソールに192.168.2.100からの通信内容が表示されることを確認
4. HOST3で「tcpdump」を実行して待機
5. HOST1で以下を実行
```
# ping 192.168.2.100
```
6. HOST3側のコンソールに192.168.1.100からの通信内容が表示されることを確認。
7. 双方ともに表示が確認できれば通信成功。