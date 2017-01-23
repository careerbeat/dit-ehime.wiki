`sudo yum install vim` コマンドを実行後、PYCURL ERROR 6が出続ける場合は下記のコマンドを実行する。

## 1. DNSサーバーのファイルを編集
`sudo vi /etc/resolv.conf`

## 2. 既存のネームサーバーの上にGOOGLEのを追記
`nameserver 8.8.8.8`