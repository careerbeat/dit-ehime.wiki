##  ①まずはじめに

1.ファイアウォールの無効化<br>
/etc/init.d/iptables stop<br>

2.iptables サービスを自動起動しないように設定<br>
chkconfig iptables off<br>

3.SELinux の無効化<br>
vi /etc/sysconfig/selinux<br>
7 SELINUX=disabled ← disabled に変更<br>

4.SELinux の無効にするために再起動<br>
shutdown -r now<br>

5.NetworkManager サービスの無効化<br>
chkconfig NetworkManager off<br>
service NetworkManager stop<br>
.network サービスの有効化と起動<br>
chkconfig network on<br>
service network start<br>

7.ネットワークインターフェースの設定ファイルの確認<br>
/etc/sysconfig/network-scripts/ifcfg-eth0<br>
      1 DEVICE=eth0<br>
      2 HWADDR=08:00:27:98:83:8C  ←VertualBoxの設定とあわせる<br>
      3 TYPE=Ethernet<br>
      4 UUID=f46d61bd-7151-4b4b-aaa8-13ca604e9227<br>
      5 ONBOOT=yes<br>
      6 NM_CONTROLLED=yes<br>
      7 BOOTPROTO=none<br>
      8 IPADDR=192.168.1.100<br>
      9 GATEWAY=192.168.1.1<br>

vi /etc/sysconfig/network<br>
      1 NETWORKING=yes<br>
      2 HOSTNAME=host3.fuji.jp<br>
      3 GATEWAY=192.168.1.1<br>

## ②DNS
1.named  サービスを自動起動するように設定<br>
chkconfig named on<br>

2.正引きのゾーンの追加<br>
vi /etc/named.conf<br>
     11         listen-on port 53 { 127.0.0.1;  192.168.1.100; };<br>
     >>略<br>
     17         allow-query     { any; };<br>
     >>略<br>
     20 //      dnssec-enable yes;<br>
     21 //      dnssec-validation yes;<br>
     >>略<br>
     44 zone "fuji.jp" IN {<br>
     45  type master;<br>
     46  file "fuji.jp.zone";<br>
     47  allow-update { none; };<br>
     48 };<br>

3.ゾーンファイルの作成<br>
cd /var/named<br>
cp -p named.empty fuji.jp.zone<br>
vi /var/named/fuji.jp.zone<br>
      1 $TTL 3H<br>
      2 $ORIGIN fuji.jp.<br>
      3 @       IN SOA host3 root (<br>
      4                                         2012040601      ; serial<br>
      5                                         1D      ; refresh<br>
      6                                         1H      ; retry<br>
      7                                         1W      ; expire<br>
      8                                         3H )    ; minimum<br>
      9         NS      host3.fuji.jp.<br>
     10         MX 10   host3.fuji.jp.<br>
     11 <br>
     12 host3  A 192.168.1.100<br>
     13 www    A 192.168.1.100<br>
     14 mail   A 192.168.1.100<br>
     15 vhost1 A 192.168.1.100<br>
     16 vhost2 A 192.168.1.100<br>


4.BIND を起動<br>
service named start<br>

5.nameserverの設定<br>
vi /etc/resolv.conf<br>
     3 nameserver 192.168.1.100<br>

6.nslookup コマンドで名前解決できるかを確認<br>
nslookup host3.fuji.jp<br>
nslookup www.fuji.jp<br>
nslookup mail.fuji.jp<br>

## ③sendmail<br>
1.sendmail.mc を変更し、sendmail.cf を作成する<br>
cd /etc/mail<br>
vi sendmail.mc<br>
     52 TRUST_AUTH_MECH(`EXTERNAL DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')dnl<br>
     53 define(`confAUTH_MECHANISMS', `EXTERNAL GSSAPI DIGEST-MD5 CRAM-MD5 LOGIN PLAIN')dnl<br>

    116 dnl DAEMON_OPTIONS(`Port=smtp,Addr=127.0.0.1, Name=MTA')dnl<br>
make<br>
vi local-host-names<br> 
      1 # local-host-names - include all aliases for your machine here.<br>
      2 fuji.jp<br>

2.sendmailを再起動<br>
service sendmail restart<br>

3.saslauthd サービスの起動<br>
service saslauthd restart<br>
chkconfig saslauthd on<br>

4.Dovecot の設定<br>
vi /etc/dovecot/conf.d/10-mail.conf<br>
     31 mail_location = mbox:~/mail:INBOX=/var/mail/%u<br>
    123 mail_access_groups = mail<br>

vi /etc/dovecot/conf.d/10-auth.conf<br>
      9 disable_plaintext_auth = no<br>

     97 auth_mechanisms = plain login<br>

5.Dovecot を起動<br>
service dovecot restart<br>
chkconfig dovecot on<br>

