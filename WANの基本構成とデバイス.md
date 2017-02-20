# WANの基本構成とデバイス

|WANデバイス|説明|
|:---:|:---|
|DTE<br>（Data Terminal Equipment）|DCEを介して　WANと接続を行い通信する<br>WANがシリアル回線の場合、DCEから供給されるクロック信号を利用して通信する|
|DCE<br>（Data Circuit-Terminating Equipment）|DTEから送られる信号をDCEが接続している網に適した信号に変換して送信する<br>WANがシリアル回線の場合、クロック信号を送信する|
|CPE<br>（Customer Premises Equipment）|契約した加入者宅に設置される通信機器の総称<br>DSUなどのDCEだけでなくルータなどのDTEなども含まれる|
|分解点|キャリアと加入者の責任分解点<br>日本では、責任分解点はDCE以降はキャリア側、<br>DCEまでの配線部分までが加入者（企業）側となっている|
|ローカルループ|加入者の敷地にある責任分解点からキャリア網のWAN機器までの回線のこと<br>WANの種類によって下記のように呼び名が変わる<br>WANがPSTNやISDNの場合：ローカルループ<br>WANが上記以外：アクセス回線|

## DCEの代表例

|DCE|説明|
|:---:|---|
|モデム|PSTN<sup>※</sup> (Public Switched Telephone Network) との接続時に使用される<br>アナログ接続となるので、モデムはアナログのローカルループを終端する|
|DSU|ISDN<sup>※</sup> (Integrated Service Digital Network) との接続か、デジタル専用線との接続時に使用される<br>デジタル接続となるので、DSUはデジタルのローカルループを終端する|
|ONU|IP-VPNや広域イーサネットとの接続か、高速なデジタル専用線との接続時に使用される<br>訳は光回線終端装置(Optical Network Unit) なので、アクセス回線は光ファイバー|

※PSTN：公衆電話網。ISDNとの違いは[３節で説明](https://github.com/careerbeat/dit-ehime/wiki/WAN-%E5%9B%9E%E7%B7%9A%E3%81%AE%E7%A8%AE%E9%A1%9E-(-%E5%B0%82%E7%94%A8%E7%B7%9A%E3%80%81PSTN%E3%80%81ISDN-)#%E4%BA%A4%E6%8F%9B%E5%9E%8B---%E5%9B%9E%E7%B7%9A%E4%BA%A4%E6%8F%9B---pstn)<br>

# DTEとDCEのケーブル接続

## 現在の主流
現在企業ネットワークで使用されている主なWANサービス<br>
** [インターネットVPN]　⇒　[IP-VPN]　⇒　[広域イーサネット]　⇒　[専用線]** <br>
の順位で使用されている<br>
<br>
IPVPN、広域イーサネットを使用しているので、DCEが「 **ONU** 」になることが多い

![](http://www.infraexpert.com/network/wan3.gif)

**DTEとDCEとの接続ケーブルは、RJ45のLANケーブル(UTPケーブル）を使用するのが極めて一般的**

# Ciscoルータでの検証接続
以下に記すコマンドはCiscoルータを起動後に使えるコマンドである。<br>
Ciscoについて知りたくば[こちら](http://www.infraexpert.com/study/study17.html)で勉強してください。<br>
(今回の学習には特に関係ありません)

## Ciscoルータとは
平たく言うと、業務用のルーターとして世界シェアが最も高いルーター<br>
検証目的で2台のルータ間をDCEなしで、シリアルケーブルにより接続する事ができる

### バックツーバックケーブル
2台のCiscoルータを直結できるシリアルケーブル

### clock rate bps
**ルータでDCEとしてクロック信号を供給する** コマンド<br>
バックツーバックケーブルを使用する場合、１台のルータがDTE、もう１台のルータがDCEとして動作させるので、本来のDCEの役割同様にクロック信号をDTEに対し供給する必要がある<br>

引数にクロック単位(bps)を指定する

### show controllers
上記コマンド実行後、**正しくDCEとして動作をして、クロック供給しているか確認する** コマンド

### show interfaces
Ciscoルータのインターフェースのステータスを確認できるコマンド<br>
他にもインターフェースで送受信したパケットの統計情報や5分間平均のスループット情報も確認できる

### bandwidth kbps
ルーティングを行う上で必要なメトリック値を正確に算出するために、<br>
上記コマンドで確認できる帯域幅の **BWという部分を変更するコマンド**<br>
<br>
EIGRPやOSPFなどのルーティングプロトコルではこのBWという値を見てメトリック値を算出している