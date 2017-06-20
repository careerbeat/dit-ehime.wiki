### バーチャルホスト構築する

①バーチャルホスト用のドキュメントルートディレクトリを作成する

	# mkdir /var/www/html/xxxxx.xxx

②バーチャルホストの有効化をする(XXXXXはサーバ名)

	# vim /etc/httpd/conf/httpd.conf
	#ServerName XXXXX:80(行頭に#を追加してコメントアウト)
	NameVirtualHost *:80(コメント解除してバーチャルホストの有効化)

③バーチャルホストの設定ファイルを作成
(xxxxx.xxxはドメイン名)

	# vim /etc/httpd/conf.d/virtualhost-xxxxx.xxx.conf
	<VirtualHost *:80>
		ServerName xxxxx.xxx
		DocumentRoot /var/www/html/xxxxx.xxx
		ErrorLog logs/xxxxx.xxx-error_log
		CustomLog logs/xxxxx.xxx-access_log combined env=!no_log
	</VirtualHost>

次のように記述すると、ポートによるアクセス制限が可能となる

	# vim /etc/httpd/conf.d/virtualhost-xxxxx.xxx.conf
	Listen 8080
	NameVirtualHost xxxxx.xxx:8080
	<VirtualHost xxxxx.xxx:8080>
		ServerName xxxxx.xxx
		DocumentRoot /var/www/html/xxxxx.xxx
		ErrorLog logs/xxxxx.xxx-error_log
		CustomLog logs/xxxxx.xxx-access_log combined env=!no_log
	</VirtualHost>

④未定義ホスト名でアクセスされた際に、アクセス拒否をする

	# vim /etc/httpd/conf.d/virtualhost-00.conf
	<VirtualHost *:80>
		ServerName any
		<Location />
			Order deny, allow
			Deny from all
		</Location>
	</VirtualHost>

⑤設定した後にhttpdの再起動をする

	# service httpd restart

### DNSサーバの設定
①**/etc/named.conf**にドメインのゾーンを定義する

	zone "xxxx.xxx" IN {
		type　master;
		file "xxxx.xxx.zone";
		allow-update{ none; };
	};

②次に定義したゾーンの内容を記述したゾーンファイルの作成する

	# cd /var/named
	# cp -p named.empty xxxx.xxx.zone

③作成したゾーンファイルを編集する
	
	# vim /var/named/xxxx.xxx.zone

④ホスト名とIPアドレスの対応を定義する
※シリアルナンバーは例

	$TTL 3H
	$ORIGIN xxxx.xxx.
	@		IN SOA   ホスト名 root (
					2017062001		; serial
					1D		; refresh
					1H		; retry
					1W		; expire
					3H )	; minimum
		NS  	ホスト名.xxxx.xxx.

	ホスト名	A 	xxx.xxx.xxx.xxx
	(以下省略)

⑤修正後、DNSサーバを再起動する

	# service named restart