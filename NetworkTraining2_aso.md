# NetworkT raining Part2

### トレーニング内容
下記のネットワーク構成でvm01から存在しないIPアドレス宛てのパケットをiptablesでnatし、別のIPアドレスで受け取ることができるか検証する

### ネットワーク構成
<img src="https://user-images.githubusercontent.com/29361768/27066940-a026ffe0-5042-11e7-8046-58f664495894.jpg" width="700px">

|ホスト名|NIC|IPアドレス|
|:---|:---|:---|
|vm01|eth0|192.168.100.1|
|vm02|eth0|192.168.100.2|
||eth1|192.168.200.1|
|vm03|eth0|192.168.200.3|

### 問題点
vm01から192.168.100.3宛にパケットを送ることができない。

## 解決手順

### 0. 準備
##### 0.1. ネットワークを構築する  
各ホストのIPアドレスを上記の表に合わせて設定する。  
DEVICEのethはホストごとに適切な値を設定する。
本環境では以下のように設定した。  

|ホスト名|NIC|IPアドレス|
|:---|:---|:---|
|vm01|eth3|192.168.100.1|
|vm02|eth5|192.168.100.2|
||eth6|192.168.200.1|
|vm03|eth4|192.168.200.3|

<img src="https://user-images.githubusercontent.com/29361768/27067110-f5360a5c-5043-11e7-8b9e-33cb0d819932.PNG">

##### 0.2. vm02のipfowardの値を変更する  
vm02は他ホストへパケットを飛ばす必要があるため、/etc/sysctl.conf 内の net.ipfoward の値を編集し、0から1に変更する

### 1. vm01のルーティングを追加する
同一ネットワーク内のホストへのpingを飛ばせるようにする。  
ルーティングテーブルに設定を追加し、 ***192.168.100.2*** へpingを飛ばせるようにする。

<img src ="https://user-images.githubusercontent.com/29361768/27067148-3a15a934-5044-11e7-8ba9-6b84be4bad92.PNG">

ここで、vm01から ***192.168.200.3*** へパケットは送ることができないため、  
vm01にスタックルーティングを追加し、vm02へ送るようにする。

<img src ="https://user-images.githubusercontent.com/29361768/27067455-f7ec5d12-5045-11e7-959c-c5b96f47ce7d.PNG">

これで ***192.168.100.3*** 宛てのパケットがvm02へ届くようにある。

### 2. DNAT設定

存在しない宛先IPアドレス ***192.168.100.3*** を、 ***192.168.200.3*** に変換するため、  
vm02のiptablesにDNATの設定を追加する。

<img src="https://user-images.githubusercontent.com/29361768/27067684-2689d310-5047-11e7-87f8-d4bf96f0cece.PNG">

設定した後にvm01から ***192.168.100.3*** へpingを飛ばすと、
vm03にvm01からのpingが届いていることが確認できる。

### 3. SNAT設定

vm01からvm03へpingは届けることができたが、vm01への返信は来ていない。  
vm02のiptablesにSNATの設定を追加する。

<img src="https://user-images.githubusercontent.com/29361768/27067713-516a3084-5047-11e7-89af-6a089f77d953.PNG">

設定した後にvm01から ***192.168.100.3*** へpingを飛ばすと、
vm03からの応答が帰ってきていることが確認できる。

### 4. 結果
vm01から ***192.168.100.3*** へpingを飛ばした際の結果を表示する。

#### ・vm01
***192.168.100.3*** にpingを飛ばす  
<img src="https://user-images.githubusercontent.com/29361768/27070396-ce593b92-5053-11e7-82b1-1ebb9624a64f.PNG">

#### ・vm02
tcpdumpにより通信状況を確認する  
<img src="https://user-images.githubusercontent.com/29361768/27070314-7c31bea2-5053-11e7-86fb-62734fb0bed8.PNG">

<img src="https://user-images.githubusercontent.com/29361768/27070319-7f453830-5053-11e7-9692-9ef3d5e65b37.PNG">

#### ・vm03
tcpdumpにより通信状況を確認する  
<img src="https://user-images.githubusercontent.com/29361768/27070322-81f3f206-5053-11e7-840e-2c3541cc1aed.PNG">