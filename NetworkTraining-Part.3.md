# iptablesを利用してNATサーバーを構築

クライアントからWebサーバへNATして接続できるか検証

## 事前準備
|仮想マシン|インターフェイス|
|:---:|:---|
|example2.local|eth0：192.168.1.2|
|example.local|eth0：192.168.1.1<br>eth1：192.168.0.30|
|web.local|eth0：192.168.0.45|

## 実習の概要
example2からNATルーターを中継してWebサーバへ接続

<font color="#FF0000">クライアント</font>:example2<br>
<font color="#00FF00">NATルータ</font>:example<br>
<font color="#0000FF">サーバ</font>:web

![masquerade_verification_environment2](https://cloud.githubusercontent.com/assets/25141356/23239587/7fe4eeec-f9ab-11e6-9571-7ef2f1c5d183.jpg)

# 実行手順(クライアント ⇒ サーバ)

実行手順はNetworkTraining Part.2の知識でカバーできます。<br>
そのため用語の解説等については<br>
[NetworkTraining Part.2 まとめ](https://github.com/careerbeat/dit-ehime/wiki/NetworkTraining-Part.2)を参考にしてください。

## <font color="#00FF00">①NATルーターでMASQUERADE設定</font>
```
example# iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -d 192.168.0.0/24 -j MASQUERADE
```

## <font color="#00FF00">②iptablesの設定を反映</font>
```
example# service iptables save
```

※一時的に設定を変更する場合には必要ではない

## <font color="#00FF00">③NATの設定を確認</font>
```
example# iptables -t nat -nL -v
```

以下のように記載されていれば成功

```
pkts bytes target     prot opt in     out     source               destination
    1    60 MASQUERADE  all  --  *      *       192.168.1.0/24       192.168.0.0/24
```

## <font color="#00FF00"> ④IP転送の許可 </font>
```example# vim /etc/sysctl.conf```

### net.ipv4.ip_forwardのパラメータを1に変更する
```net.ipv4.ip_forward = 1```<br>
初期の状態ではパラメータが0になっている

### sysctl.confの設定を反映する
```example# sysctl -p```

## <font color="#FF0000">⑤クライアントのルーティングテーブルに経路を追加</font>
```example2# route add default gw 192.168.1.1```

routeコマンドを実行して、
ルーティングテーブル内にdefaultがあれば成功<br>
```example2# route ```

## <font color="#0000FF">⑥サーバのルーティングテーブルに経路を追加</font>
```web# route add default gw 192.168.0.30```

routeコマンドを実行して、
ルーティングテーブル内にdefaultがあれば成功<br>
```web# route ```

## <font color="#0000FF">⑦Webサーバの立ち上げ</font>
```web# service httpd start```

## <font color="#FF0000">⑧Webサーバーへのアクセス</font>
```example2# wget http://192.168.0.45/index.html```

※クライアントのブラウザから<br>
"http://192.168.0.45/index.html"<br>
アクセスして確認すると良い

# 実行手順(サーバ ⇒ クライアント)

## <font color="#FF0000">①httpの待ち受けポートの変更</font>
```example2# vim /etc/httpd/conf/httpd.conf```

HTTPの待ち受けポートを80から8080に変更する<br>
```Listen 8080```

## <font color="#FF0000">②httpdの再起動</font>
```example2# service httpd restart```

## <font color="#00FF00">③NATルータのiptablesを設定
サーバから80ポートで接続した場合に、<br>
8080接続にNATルータが変換できるようにする

```example# iptables -t nat -A PREROUTING -s 0.0.0.0/0.0.0.0 -d 192.168.1.0/24 -p tcp --dport 80 -j DNAT --to 192.168.1.2:8080```<br>

```example# iptables -t nat -A POSTROUTING -s 0.0.0.0/0.0.0.0 -d 192.168.1.0/24 -j MASQUERADE```<br>

## <font color="#00FF00">④iptablesの設定を反映</font>
```example# service iptables save```

※一時的に設定を変更する場合には必要ではない

## <font color="#0000FF">⑤クライアントへのアクセス</font>

```example2# wget http://192.168.1.2/index.html```

※サーバのブラウザから<br>
"http://192.168.1.2/index.html"<br>
アクセスして確認すると良い
