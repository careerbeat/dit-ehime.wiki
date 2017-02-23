# iptablesを利用してNATサーバーを構築

ネットワーク構成でクライアントからWebサーバへNATして接続できるか検証

## 事前準備
|仮想マシン|インターフェイス|
|:---:|:---|
|example2.local|eth0：192.168.1.2|
|example.local|eth0：192.168.1.1<br>eth1：192.168.0.30|
|web.local|eth0：192.168.0.45|

## 実習の概要
example2からNATルーターを中継してWebサーバへ接続

クライアント:example2<br>
NATルータ:example<br>
サーバ:web


![masquerade_verification_environment2](https://cloud.githubusercontent.com/assets/25141356/23239587/7fe4eeec-f9ab-11e6-9571-7ef2f1c5d183.jpg)

# ①実行手順(クライアント ⇒ サーバ)
## NATルーターでMASQUERADE設定
`# iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -d 192.168.0.0/24 -j MASQUERADE`

## ②iptablesの設定を反映
`# service iptables save`

※一時的に設定を変更する場合には必要ではない

## ③NATの設定を確認
`# iptables -t nat -nL -v`

以下のように記載されていれば成功

`pkts bytes target     prot opt in     out     source               destination`<br>
`    1    60 MASQUERADE  all  --  *      *       192.168.1.0/24       192.168.0.0/24`

## ④IP転送の許可
`# vim /etc/sysctl.conf`

### net.ipv4.ip_forwardのパラメータを1に変更する
`net.ipv4.ip_forward = 1`<br>
初期の状態ではパラメータが0になっている


### sysctl.confの設定を反映する
`# sysctl -p`

## ⑤クライアントとサーバのルーティングテーブルに経路を追加
クライアント<br>
`# route add default gw 192.168.1.1`

サーバ<br>
`# route add default gw 192.168.0.30`

## ⑥Webサーバの立ち上げ
`# service httpd start`

## ⑦Webサーバーへのアクセス
`# wget http://192.168.0.45/index.html`

※クライアントのブラウザから<br>
"http://192.168.0.45/index.html"<br>
アクセスして確認すると良い

# 実行手順(サーバ ⇒ クライアント)

## HTTPの待ち受けポートの変更
`vim /etc/httpd/conf/httpd.conf`<br>
HTTPの待ち受けポートを80から8080に変更する<br>
`Listen 8080`

## NATルータのiptablesを設定
サーバから80ポートで接続した場合に、<br>
8080接続にNATルータが変換できるようにする

`iptables -t nat -A POSTROUTING -s 0.0.0.0/0.0.0.0 -d 192.168.1.0/24 -j MASQUERADE`<br>
`iptables -t nat -A PREROUTING -s 0.0.0.0/0.0.0.0 -d 192.168.1.0/24 -p tcp --dport 80 -j DNAT --to 192.168.1.2:8080`