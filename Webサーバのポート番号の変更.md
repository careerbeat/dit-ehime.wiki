
### Webサーバのポート番号の変更

①Webサーバの設定ファイルを編集する。

	vim /etc/httpd/conf/httpd.conf


Listenディレクティブのポート番号を変更する。
今回は8080番ポートに変更する。

	# Listen: Allows you to bind Apache to specific IP addresses and/or
	# ports, in addition to the default. See also the <VirtualHost>
	# directive.
	#
	# Change this to Listen on specific IP addresses as shown below to 
	# prevent Apache from glomming onto all bound IP addresses (0.0.0.0)
	#
	#Listen xx.xx.xx.xx:xx
	#Listen 80　　#デフォルト80番をコメントアウト
	Listen 8080

②Webサーバを再起動する。

	service httpd restart

③ブラウザでアクセスして確認する。

変更後のポート番号でアクセスして、正常にページが表示されれば完了です。

[一覧に戻る](https://github.com/careerbeat/dit-ehime/wiki/aso_saiki_Week3)