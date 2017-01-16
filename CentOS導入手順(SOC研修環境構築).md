# 1. VirutualBox (5.1.12) のインストール
 1 https://www.virtualbox.org/からWindows版のexeファイルをダウンロードする
 
 2 ダウンロードしたexeファイルを実行し、SetUp画面を起動する
 
 3 「Next」を押す
 
 4 変更を行わず「Next」を押す
 
 5 上から3つ目まで全てチェックを外して、「Next」を押す
 
 6 「Yes」を押す
 
 7 「Install」を押す
 
 8 インストール完了後、「Finish」を押す
 
*******************************************************************
 
# 2. Vagrant (1.9.1) のインストール
 1 https://www.vagrantup.com/からWindows版のmsiファイルをダウンロードする
 
 2 ダウンロードしたmsiファイルを実行し、SetUp画面を起動する
 
 3 「Next」を押す
 
 4 チェックを入れて、「Next」を押す
 
 5 変更を行わず、「Install」を押す
 
 6 「Install」を押す
 
 7 インストール完了後、「Finish」を押す
 
 8 ダイアログが出てくるので、[Yes]を押してPCを再起動する
 
*******************************************************************
 
# 3. PuTTYのインストール
 1 http://www.chiark.greenend.org.uk/~sgtatham/putty/download.htmlからWindows版のmsiファイルをダウンロードする
 
 2 ダウンロードしたmsiファイルを実行し、SetUp画面を起動する
 
 3 「Next」を押す
 
 4 変更を行わず「Next」を押す
 
 5 変更を行わず「Install」を押す
 
 6 「Finish」を押す
 
*******************************************************************
 
# 4. 仮想マシンの構築
 1 コマンドプロンプトを起動する
 
 2 vagrantのプラグイン導入
　
コマンド： vagrant plugin install vagrant-vbguest
　
「installed the plugin 'vagrant-vbguest （0.13.0）'!」が表示されたらOK
　
　3 今後複数の仮想マシンを作ることを想定して、それらをまとめるフォルダ（SocVagrant）を作る
　コマンド： mkdir SocVagrant
　
　4 作成したフォルダ (SocVagrant) に移動する
　コマンド： cd SocVagrant ([C:\Users\[ユーザ名]\SocVagrant\])
　
　5 仮想マシンを作るフォルダを作る
　コマンド： mkdir SocCentOS
　
　6 作成したフォルダ (SocCentOS) に移動する
　コマンド： cd SocCentOS  ([C:\Users\[ユーザ名]\SocVagrant\SocCentOS])
　
　7 仮想マシン設定用のVagrantfileを作る
　コマンド： vagrant init bento/centos-6.8
　「`vagrantup.com` for more information on using Vagrant.」が表示されたらOK
　
　8 [Vagrantfile]を右クリックし、任意のテキストエディタで開く （例:サクラエディタ）
　     下記パスの直下に[Vagrantfile]が配置されている
　     [C:\Users\[ユーザ名]\SocVagrant\SocCentOS\]
　
　9 29行目辺りに[# config.vm.network "private_network", ip: "192.168.33.10"]
　     という記述があるので、[#]を削除 （コメントアウト解除）
　
　10 保存し閉じる
　
　11 仮想マシンを起動する（少し時間かかります）
　コマンド： vagrant up
　「default: /vagrant => [C:\Users\[ユーザ名]\SocVagrant\SocCentOS\]」が表示されたらOK
　
　12 仮想マシンの状態を確認する
　コマンド： vagrant status
　「simply run `vagrant up`.」が表示されたらOK

*******************************************************************

# 5. PuTTYで仮想マシンにログインする
　1 PuTTYを起動する （[PuTTY 設定]画面が立ち上がる）
　
　2 「Host Name (or IP address)」の入力欄に「192.168.33.10」を入力し、「開く」を押す
　
　3 画面が立ち上がり、「login as:」 が表示されるので「vagrant」を入力しEnterを押す
　
　4 「vagrant@192.168.33.10's password:」 が表示されるので「vagrant」を入力しEnterを押す
　     ※このとき入力している文字は表示されないので注意する事
　     「[vagrant@localhost ~]$」が表示されたらOK
　
　5 画面を閉じる