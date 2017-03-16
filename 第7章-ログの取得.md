[HACK#72 Syslogサーバによるログの集中管理]()

[HACK#73 Syslogの運用管理]()

[HACK#75 ログの自動解析]()

[HACK#76 ログの自動監視]()

[HACK#77 リモートコンピュータからのログの集約]()

[HACK#78 プロセス監視によるユーザーの行動記録]()

[HACK#79 コンピュータの集中監視]()

# HACK#72 Syslogサーバによるログの集中管理
## 概要
- ログを専用のサーバに集約して、ネットワーク上に散在するコンピュータの監視を効率化する
- ネットワーク上に散在するコンピュータそれぞれがログを管理していると、コンピュータに侵入された場合にログが改ざんされる可能性がある

## 背景
### Linuxのシステムログ
- 自動的に記録される必要最低限のログをシステムログという
- UNIX系OSのシステムログは「syslog」が出力する
- 実際にログを出力しているプログラム(デーモン)は「syslogd」である

### システムログの集中管理の必要性
HACK #5で述べた通り、コンピュータのログは改ざんされる可能性がある

HACK #5ではログファイル自体の権限を変更して変更や削除ができないようにした

ここでは、コンピュータのログを別の場所にあるログ専用のサーバに格納して、たとえコンピュータ上のログが改ざんされても改ざん前のログが残るようにする

コンピュータのログをサーバに格納するには、ネットワークでログを転送しなければならない

それを実現するために「syslogd」がリモートコンピュータからログを受信できるようにする

## 前提知識
CentOS6ではsyslogdの変わりに「rsyslog」が標準のsyslogデーモンとして採用されている

rsyslogの「r」はreliableの頭文字で信頼性を意味する

syslogdはログを転送するためにudpポートを使用するが、rsyslogdはtcpポートを使用されており信頼性が確保されている

そこで、CentOS6の標準で信頼性のあるログ転送が行えるrsyslogdを用いたログの集中管理方法を解説する

### ログサーバを安全に運用するための注意点
- ログサーバのユーザー名とパスワードをほかのサーバと同じにしない(サーバーへの侵入を困難にする)
- 複数のサーバからログの転送を行う場合、ログサーバの容量を十分に確保する

## 確認方法
### ログ受信側ホスト(ログサーバ)の設定
1. 「/etc/sysconfig/syslog」に下記を追記しましょう
 <pre>
 SYSLOGD_OPTIONS="-m 0 -r"
 </pre>

1. rsyslog(サーバ側)の設定を行いましょう
 <pre>
 # vi /etc/rsyslog.conf

 #$ModLoad imtcp
 #$InputTCPServerRun 514
   ↓
 $ModLoad imtcp
 $InputTCPServerRun 514 
 </pre>

1. ポートを開放して、rsyslogを再起動しましょう
 iptables で UDP, TCP の514番ポートを開けておきます
 <pre>
 # vi /etc/sysconfig/iptables
 -A INPUT -m state --state NEW -m udp -p udp --dport 514 -j ACCEPT
 -A INPUT -m state --state NEW -m tcp -p tcp --dport 514 -j ACCEPT
 # /etc/init.d/iptables restart
 </pre>
 上記の編集が完了したらrsyslog 再起動します
 <pre>
 # /etc/rc.d/init.d/rsyslog restart
 システムロガーを停止中:                                    [  OK  ]
 システムロガーを起動中:                                    [  OK  ]
 </pre>

### ログ送信元ホストの設定
1. rsyslog(クライアント側)の設定を行いましょう
　<pre>
　# vi /etc/rsyslog.conf
　# authpriv.* 認証に関するログを centos に転送する場合
　authpriv.*  @{受信側のIPアドレス}:514
　
　# 72行目からのコメントを解除して有効にする
　$WorkDirectory /var/lib/rsyslog # where to place spool files
　$ActionQueueFileName fwdRule1 # unique name prefix for spool files
　$ActionQueueMaxDiskSpace 1g # 1gb space limit (use as much as possible)
　$ActionQueueSaveOnShutdown on # save messages to disk on shutdown
　$ActionQueueType LinkedList # run asynchronously
　$ActionResumeRetryCount -1 # infinite retries if host is down
　</pre>
　上記の編集が完了したらrsyslog 再起動します
　<pre>
　# /etc/rc.d/init.d/rsyslog restart
　システムロガーを停止中:                                    [  OK  ]
　システムロガーを起動中:                                    [  OK  ]
　</pre>

以上で設定は完了です

実際にログが送信されているかを以下のように確認しましょう

- 受信側
<pre>
tail -f /var/log/secure
</pre>

- 送信側 (今回は認証関係のログを送信しているので、sshで確認する)
<pre>
ssh localhost
</pre>

受信側にログが出力されない場合はIPアドレスやiptablesの設定が間違っている可能性があります

その場合はiptablesを初期化したり、そもそもログが送信されているかなどを確認して、設定を見直しましょう

ログサーバへ転送されたログは、ログサーバのsyslog.confの内容に従って処理されるので、受信側の設定を見直しましょう

# HACK#73 Syslogの運用管理
## 概要
- rsyslogのフィルタを利用してログの分類を行う
- デフォルトではフィルタが設定されていないため、様々なサービスが出力するが分類されていない

## 背景
syslogやrsyslogのデフォルトの設定では、Sendmailやsudo、BINDなど様々なサービスのログが/var/log/messagesに混在して記録される

そのため、記録されたログの中から該当サービスのログを見つけるのは大変な作業である

そこで、syslogやrsyslogの設定を変更して、ある基準に従ってログが振り分けられるようにしていく

このHACKでは、CentOS6に標準で採用されているrsyslogにおける設定方法を解説していく

## 前提知識
まず、rsyslogの設定は/etc/rsyslog.confで行う

### rsyslog.confのフォーマット
- スペースまたはタブで区切られた2つのフィールド「selector」と「action」で構成されている
  - selector：取得するログの指定
  - action：取得したログの出力先の指定
<pre>selector    action</pre>

### selector
- 「facility」と「priority」を「.」（ピリオド）で接続したもの
- 特定のactionに対して複数のselectorを指定したい場合は、「;」（セミコロン）で接続する
<pre>
facility.priority{;facility.priority}
</pre>

### facility
- ログの分類に当たるものである
- facilityを複数指定する場合は「,」（カンマ）で接続する

#### facilityで指定できるキーワード
| facility | 対象のログ |
|----------|----------|
| auth（security） | 認証サービスのメッセージ（現在はauthprivが推奨されている） |
| authpriv | 認証サービス（カテゴリはauthと同じ。authとは出力結果が異なる） |
| cron | cronのメッセージ |
| daemon | デーモンのメッセージ |
| kern | カーネルのメッセージ |
| lpr | プリンタサービスのメッセージ |
| mail | メールサービスのメッセージ |
| news | ニュースサービスのメッセージ |
| syslog | syslogのメッセージ |
| user | ユーザープロセスのメッセージ |
| uucp | uucp転送を行うプログラムのメッセージ |
| local0～7 | アプリケーションに依存する |

※local0からlocal7は、特定のプログラムが所属するfacilityを既存のものと分けたいときに利用する

### priority
- プログラムが出力するメッセージのうち、ログのレベルの重要度を設定する
- 通常の設定では、指定したpriority以上のログが出力される(重要度の低いpriorityほどメッセージが多くなる)
- 指定したpriority以下のログを出力したい場合は、priorityの前に「!」をつける
- 指定したpriorityのみのログを出力したい場合は、priorityの前に「=」をつける
- priorityを「*」にすると、全てのメッセージを出力できる

#### priorityで指定できるキーワード
| priority | 内容 |
|-------|-------|
| priority | 内容 |
| debug | デバッグ情報 |
| info | 情報 |
| notice | 通知 |
| warn | 警告 |
| err | 一般的なエラー |
| crit | 致命的なエラー |
| alert | 緊急に対処すべきエラー |
| emerg | システムが落ちるような状態 |

※下になるほど重要度が高くなる

### action
- selectorで指定したログをどこに、あるいはどのように出力するかを設定する
  - ファイルパスを記述すると、どのファイルに出力するかを指定できる
  - 「|」(パイプ)を利用することで、ログを他のプログラムに渡すことができる
  - 「@ホスト名」と記述することで、ログを他のホストに渡すことができる
  - ユーザー名を記述することで、ログを指定したユーザーのコンソールに表示することができる

以上を踏まえて、実際のrsyslog.confの中身を確認してみる

## 確認方法
<pre>
*.info;mail.none;authpriv.none;cron.none /var/log/messages　1.
authpriv.* /var/log/secure　　2.
mail.* /var/log/maillog　　3.
cron.* /var/log/cron　　　4.
*.emerg *　　　　　　　　　　5.
uucp,news.crit /var/log/spooler　　　6.
local7.* /var/log/boot.log　　7.
</pre>

1. authprivとcronを除いたすべてのfacilityでinfo以上のメッセージを/var/log/messagesに出力
1. authprivのfacilityはすべてのメッセージを/var/log/secureに出力
1. mailのfacilityはすべてのメッセージを/var/log/maillogに出力
1. cronのfacilityはすべてのメッセージを/var/log/cronに出力
1. すべてのfacilityでemergのメッセージをオンラインユーザーのコンソールへ出力
1. uucpとnewsのfacilityでcrit以上のメッセージを/var/log/spoolerへ出力
1. local7のfacilityのすべてのメッセージを/var/log/boot.logへ出力

# HACK#75 ログの自動解析
## 概要
- 「Logwatch」を用いて大量に記録されたログの中から有用な情報だけを取り出す
- ネットワーク上にある全てのシステムとサービスのログを収集すると、記録される量が膨大になり、必要情報に辿り着くまでに手間がかかる

## 背景
HACK#73のようにサービスごとにログを分類したとしても、監視対象が多ければ多いほど記録されるログの量も多くなる

その大量に記録されたログの中から、人手で必要な情報を取り出していると時間が余分にかかり、精度も低下する

また、常時監視しているログでは重要なログを見落とす可能性もある

そこで、「Logwatch」を用いてログを自動で解析して必要な情報を取り出す

## 前提知識
### Logwatchとは
- ログを解析してレポートを作成するツール
- cronを利用することにより、定期的にログ解析を実行し、その解析結果をメールで送信することができる
- Logwatchによるログ解析によって、「障害の兆候」や「原因」、「稼働状況」などを知ることができる

下記でLogwatchのインストール、利用方法を解説する

## 確認方法:TODO

# HACK#76 ログの自動監視
## 概要
- 「Swatch」を用いてログのリアルタイム監視を実現し、イベント発生のアラートが出力されるようにする
- rsyslogなどでは、ログを解析することはできるがリアルタイムで監視してアラートを出す機能がない

## 背景
サーバを無防備な状態でインターネットに接続すると、数十分もすればハッキングされてしまい、ポートスキャンや脆弱性をついた攻撃、DoS攻撃などの危険性にさらされる

それらの脅威からサーバを守るためには、ログをリアルタイムで監視して迅速に対処できるようにしておかなければならない

しかし、大量のログの中からそれらを1つ1つ分析して危険性があるかどうかを判断するとなると、人力による対策には限界がある

そこで、任意のログをリアルタイムにチェックしたり、メッセージのパターンを検知してメールを投げたりできる(アラートを出す)ツール「Swatch」でログの監視を行う

## 前提知識
### Swatchとは
- サーバのログをリアルタイムで監視する
- 監視しているログと予め指定しておいたパターンがマッチングすると、ターミナルやメールなどでアラートを出すアクションを実行できる

### Swatchの設定
Swatchの設定は、任意のファイル名(swatchrc.secureなど)で設定ファイルを作成してそこに記述する

設定ファイルは下記のような書式で記述する

下記の記述によって、「パターンにマッチした文字に対して、特定のアクションをする」という設定ができる

<pre>
watchfor   /パターン/
     アクション1(行頭にTabを入れる)
     アクション2(行頭にTabを入れる)
     ……
</pre>

#### パターン
Perlの正規表現で文字列を指定する

主に下表のようなパターンがよく用いられる

| パターン | 説明 |
| --- | --- |
| /hoge/ | hogeにマッチする |
| /hoge/i | hogeの大文字、小文字どちらでもマッチする |
| /hoge|huga/ | hogeまたはhugaにマッチする |
| /ho[gn]e/ | hogeまたはhoneにマッチする |
| /hoge/,/huga/ | hogeまたはhugaにマッチする（2つのパターンに分ける） |
| /h..e/ | hで始まり、間に任意の1文字が2つ入り、eで終わる場合にマッチする |
| /ho.*e/ | hoで始まり、間に任意の1文字が0回以上の繰り返し、eで終わる場合にマッチする |

#### アクション
パターンに一致した場合に実行される

| アクション | 説明 |
| --- | --- |
| echo [modes] | ターミナルにメッセージを表示<br>modesにより表示形式を変更可能 |
| bell [N] | beep音をN回鳴らす<br>数字を指定しなければ1回 |
| exec command | 指定したコマンドを実行<br>スペース区切りでコマンドに引数を渡すことができる<br>コマンド内で「\$0」を指定すると、表示されるログそのものを意味する<br>「\$N」は、N番目のフィールドの文字列を意味する |
| mail [=address:address:…][,subject=your_text_here] | 指定されたアドレスにメールを送信<br>メールは複数指定できるほか、サブジェクトの指定が可能<br>アドレスを指定しなければswatchを起動したユーザーに送信 |
| pipe command[,keep_open] | パイプでコマンドに結果を渡す<br>keep_openを指定すると異なるパイプが実行されるか、swatchが終了するまでパイプが実行されたままになる |
| write [user:user:…] | swatchを実行しているサーバにログインしているユーザーに、writeコマンドを使用して結果を送信 |
| throttle hours:minutes:seconds,[use=message\|regex] | (後述するthreshold推奨)一度検出されたパターンが再度検出された場合、検出を抑えることができる<br>標準では「use=messges」が指定されており、同じmessagesは検出されない<br>「use=regex」を指定すると、同じ正規表現の場合は検出されない |
| continue | 通常は、マッチするパターンが検出されると指定されたアクションが実行されて終了するが、continueが指定されている場合はさらにマッチするパターンの検出が行われる |
| quit | マッチするパターンを検出するとswatchが終了 |
| threshold | track_by=”/hoge/”,type=limit,count=1,seconds=15といった具合に指定<br>track_byはマッチしする正規表現<br>typeはlimit,threshold,both<br><br>limitはcountの回数だけログを処理>limitはcountの回数だけログを処理<br>これは最初のマッチからsecondsの間だけだけ有効<br>secondsだけ時間が過ぎたら再びリセット<br><br>thresholdはcountの回数だけマッチしたら1回ログを処理<br>再びcountの数だけログがマッチすれば、もう一度ログを処理(例えばcount=3と指定すると、3回マッチして初めて一度だけ処理)<br><br>bothはcountの回数だけマッチしたらログを1回だけ処理<br>thretholdと違い、有効時間内はcountの数だけマッチしてもログは処理されない |

#### echoのmodes
| modes | 説明 |
| --- | --- |
| normal | 通常の表示 |
| bold | 太字で表示 |
| underscore | 下線で表示 |
| blink | 点滅で表示 |
| inverse | 反転して表示 |
| [color] | black、red、green、yellow、blue、magenta、cyan、whiteの色で表示 |
| [color_h] | black_、red_h、green_h、yellow_h、blue_h、magenta_h、cyan_h、white_hの色で反転 |
| random | 上記のものをランダムに使用 |

## 確認方法:TODO

# HACK#77 リモートコンピュータからのログの集約
## 概要
- 複数のコンピュータのログを1箇所に集約して、ログ管理を効率化する
- コンピュータを管理するためにはログが必要不可欠だが、複数台を管理する場合はログが散在していると管理しづらい

## 背景
複数のコンピュータは集中管理されるべきである

なぜなら、管理下にあるコンピュータが攻撃を受けた場合、集中管理されていないとその事実に気付くのが遅れる可能性がある

また、HACK#72で述べたようにログが改ざんされて、攻撃の事実を隠される可能性もある

そこで、syslogのネットワークでログを転送する機能を活用して、複数のサーバからのログを集約する

ただし、HACK#72でも述べた通り、syslogは通信にudpを使うため信頼性が確保されずにデータを失ってしまうかもしれない

また、暗号化通信をサポートしていないため何者かに通信内容を読み取られるかもしれない

上記の理由からtcpを使用した信頼性のある通信と暗号化して情報が読み取られないようにすることをサポートしている必要がある

テキストでは、tcpによる通信と暗号化通信をサポートしたsyslog-ngが紹介されているが、CentOS6には標準で同様の機能をサポートしたrsyslogが採用されているのでそれを用いる

## 前提知識
rsyslogによってリモートコンピュータからログを集約する上で下記の条件を満たしておく必要がある
- ログを送信するネットワーク機器とログを受信するrsyslog搭載が搭載されたOS(CetnOS6など)
- ログの送信側と受信側はネットワーク上で疎通が取れていること
- 受信側は514(UDP)のポートが開放されていること

※UDPのポートを開放するのは、全てのリモートコンピュータがsyslog-ngやrsyslogを使用しているとは限らないため

下記で詳細な設定方法を解説する

## 確認方法:TODO
http://hosii.net/?p=468

# HACK#78 プロセス監視によるユーザーの行動記録
## 概要
- プロセスアカウンティングによって、ユーザーの素行を監視する
- 攻撃者は部外者だけに限らず、内部犯行の可能性もある

## 背景
システムに障害が発生したとき、システム自体に起因すると推測できるものであれば、システムに記録されているログを解析すれば良い

しかし、ユーザーに起因すると推測できるものであれば、ユーザーの行動を常時監視していなければ原因を追究できない

ユーザーの行動を監視するためには、「プロセスアカウンティング」を行うと良い

プロセスアカウンティングは、いつどんなコマンドを実行したのかをCPU時間やメモリの使用量などとともに詳しくログに残すものである

これにより、システムへの侵入やroot権限へのアクセスに加えて、ユーザーの不審な行動を監視することができる

## 前提知識
CentOS上でプロセスアカウンティングを行うには、psacctパッケージを用いる

psacctのスタートアップスクリプトを実行するだけでプロセスアカウンティングが有効になる

psacctには、記録したデータを操作するために下記のようないくつかのコマンドがある

| コマンド | 概要 |
| --- | --- |
| ac | ユーザーがコンピュータに接続した合計時間を解析する<br>引数なしで自分の、-pオプションをつけると全ユーザーのログインした時間を表示する |
| lastcomm | 引数でユーザー名またはコマンド名またはターミナル名を指定すると、ユーザーが実行したコマンドの詳細情報を表示する |
| sa | 引数なしで実行された全てのコマンド、-uオプションをつけるとユーザーごとに実行されたコマンドを集計して表示する |

なお、プロセスアカウンティングは実行されたコマンドを全て記録するため、ログが膨大な量になる

そのため、下記サイトを参考にログのローテーションを設定することを推奨する

http://www.usupi.org/sysad/140.html

## 確認方法
1. まずプロセスアカウンティングを行うpsacctパッケージをインストールしましょう

 <pre>
 # yum install -y psacct
 </pre>

1. 次にpsacctの自動起動設定を行って、psacctを起動しましょう

 <pre>
 # chkconfig psacct on
 # /sbin/service psacct start
 </pre>

1. ac -pコマンドを実行して全ユーザーがログインしていた時間を表示しましょう

 <pre>
 # ac -p
 	root                                16.70
	total       16.70
 </pre>
 
 rootが16.70時間ログインしていたことが分かります

1. lastcomm rootコマンドを実行してrootが実行したコマンドの一覧の詳細情報を取得しましょう

 <pre>
 # lastcomm root
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:08
 awk                     root     __         0.00 secs Thu Mar 16 10:08
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:08
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:08
 pgrep                   root     __         0.00 secs Thu Mar 16 10:08
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:08
 awk                     root     __         0.00 secs Thu Mar 16 10:08
 sleep                   root     __         0.00 secs Thu Mar 16 10:07
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:07
 awk                     root     __         0.00 secs Thu Mar 16 10:07
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:07
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:07
 pgrep                   root     __         0.01 secs Thu Mar 16 10:07
 ksmtuned           F    root     __         0.00 secs Thu Mar 16 10:07
 awk                     root     __         0.00 secs Thu Mar 16 10:07
 sleep                   root     __         0.00 secs Thu Mar 16 10:06
 ac                      root     pts/0      0.00 secs Thu Mar 16 10:07
 service                 root     pts/0      0.00 secs Thu Mar 16 10:07
 psacct                  root     pts/0      0.03 secs Thu Mar 16 10:07
 touch                   root     pts/0      0.00 secs Thu Mar 16 10:07
 accton            S     root     pts/0      0.00 secs Thu Mar 16 10:07
 </pre>

1. sa -uコマンドを実行してユーザーごとにコマンドの実行履歴を集計して表示しましょう

 <pre>
 # sa -u
 root       0.00 cpu      981k mem accton           
 root       0.00 cpu    26288k mem touch            
 root       0.03 cpu    27152k mem psacct           
 root       0.00 cpu    26656k mem service          
 root       0.00 cpu     1018k mem ac               
 root       0.00 cpu    25232k mem sleep            
 root       0.00 cpu    26496k mem awk              
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.01 cpu     1563k mem pgrep            
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    26496k mem awk              
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    25232k mem sleep            
 root       0.00 cpu    26496k mem awk              
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu     1563k mem pgrep            
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    26496k mem awk              
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu     1642k mem lastcomm         
 root       0.00 cpu    25232k mem sleep            
 root       0.00 cpu    26496k mem awk              
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.01 cpu     1563k mem pgrep            
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.00 cpu    26496k mem awk              
 root       0.00 cpu    27056k mem ksmtuned         *
 root       0.01 cpu     4248k mem unix_chkpwd      
 root       0.00 cpu    26304k mem date             
 root       0.00 cpu    26304k mem date             
 root       0.02 cpu    25248k mem sadc             
 root       0.03 cpu    29216k mem crond            *
 </pre>
 
 コマンドごとにCPU時間、メモリの使用量などが確認できます

# HACK#79 コンピュータの集中監視
## 概要
- ossec HIDSを用いてネットワーク上に接続されたシステムの状態を詳細に監視して、不正アクセスの兆候を発見できるようになる
- コンピュータを単に強固にするだけでは未知の脅威から防御することができない
- 防御できないものに関しては即座に発見して、迅速な対応をとらなければならない

## 背景
近年、アンチウイルスソフトやファイアウォールでは防御できない未知の脅威が増加している

その理由は、攻撃者の目的が自己顕示からある目的を果たす(個人情報を盗むなど)ことに変化してきているからである

何としてもコンピュータに不正アクセスしようとしてあらゆる手段を試す

その結果、攻撃者に不正アクセスを許してしまう事態に陥る

つまり、不正アクセスを完全に防御することは不可能なので、不正アクセスされたときに以下に早く気付いて対策をとれるかということが重要になってくる

## 前提知識
ossec HIDSは統合監視ツールで、下記のような特徴を持つ
- 多種多様な形態のログファイルの相関分析を行うことができる
- Windows、Unix等様々なOSに対応しており、クライアント-サーバ方式で大規模なネットワークシステムの監視も行える

※Windowsではクライアント側のossecのみ提供されている

下記でCentOS6.8とWindows8におけるossec HIDSを用いた監視方法について解説する

## 確認方法
#### CentOS6.8の場合
1. まず、ossecのソースアーカイブを入手して展開しましょう

 <pre>
 wget https://bintray.com/artifact/download/ossec/ossec-hids/ossec-hids-2.8.3.tar.gz
 tar xvzf ossec-hids-2.8.3.tar.gz
 </pre>

1. 展開したディレクトリ内の```install.sh```を実行してossecをインストールしましょう

 <pre>
 cd ossec-hids-2.8.3
 . install.sh
 </pre>

1. インストール中の問い合わせには主に下記のものがあります

 * 「どの種類のインストールを選択しますか」<br>
 local：1台のコンピュータ上でossecすべてを実行する場合、agent,server：クライアント-サーバ方式にする場合<br>
 今回はクライアント-サーバ方式で構成します<br>
 先にサーバーにインストール(server)して、あとでクライアントにインストール(agent)します
 * 「整合性検査を行うデーモンを実行させますか?」<br>
 整合性検査：ファイルが改ざんされていないかを定期的にチェックします
 * 「rootkit 検知エンジンを実行させますか?」<br>
 rootkit：侵入(攻撃)者がコンピュータへのアクセスに成功したあとで実行するソフトウェアツールのセット
 * 「アクティブレスポンスを有効にしますか?」<br>
 アクティブレスポンス：既知の侵入者のIPアドレスを一定時間、自動的に遮断する機能
 * 「OSSEC HIDS サーバの IP/hostname アドレスは何ですか?」(agentを選択した場合)<br>
 serverをインストールしたコンピュータのIPアドレスを指定します

1. 下記の操作をserver上で行い、serverで管理するagentを登録します

 <pre>
 \# /var/ossec/bin/manage_agents
 ：
 Choose your actions: A,E,L,R or Q: a ← agentを登録する場合はaを入力します
 ： A name for the new agent: dojo.local ← agentの名前を入力します
 The IP Address of the new agent: 192.168.1.80 ← agentのIPアドレスを入力します
 ：
 Confirm adding it?(y/n) : y ← yを入力してagentを登録します
 </pre>

1. agentの登録に続いて、agentに与える鍵を生成します<br>
生成した鍵をagentがインポートするとserverと通信できます

 <pre>
 ：
 Choose your actions: A,E,L,R or Q: e ← 鍵を生成する場合はeを入力します
 ：
 Provide the ID of the agent to extract the key (or '\q' to quit): 001 ← agentのIDを入力します
 </pre>

1. 下記の操作をagent上で行い、server上で生成した鍵をagentにインポートします

 \# /var/ossec/bin/manage_agents
 ：
 Choose your action: I or Q: i ← 鍵をインポートする場合はiを入力します
 ：
 Paste it here (or '\q' to quit): ← ここにserver上で生成した鍵をペーストします
 ：
 Confirm adding it?(y/n) : y ← yを入力してagentに鍵をインポートします
 </pre>

1. server上およびagent上でossecを起動して監視を開始します

 <pre>
 /var/ossec/bin/ossec-control start
 </pre>

#### Windows8の場合

1. まず、```http://ossec.github.io/downloads.html```からossec agentのexeファイルダウンロードします

1. 上記でダウンロードしたexeファイルを実行してインストールします

1. CentOS6.8の場合と同様にserverにagentを登録して鍵を生成します

1. ossec agentを初回起動すると、serverのIPアドレスと鍵を問われるので入力して```Save```しておきます<br>

1. 下記の操作でossec agentを起動して監視を開始します

 <pre>
 コンピュータの管理 -> サービスとアプリケーション -> サービス -> OSSEC HIDS -> サービスの開始
 </pre>