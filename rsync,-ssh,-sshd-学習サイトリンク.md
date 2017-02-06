<h3>rsync, ssh, sshd</h3>
&gt; Vol.009 - 別のマシンにあるディレクトリと同期をとる

<a href="http://www.usupi.org/sysad/009.html">http://www.usupi.org/sysad/009.html</a>

&nbsp;

rsync -az -e ssh --delete ./douki 192.168.1.xx:./purin

rsync -az -e ssh --delete ./douki userx@192.168.1.xx:./purin

ssh-keygen -t dsa -f ~/.ssh/synckey -N
scp -p ~/.ssh/synckey.pub 192.168.1.xx:~/.ssh/

&nbsp;

&gt; Vol.010 - SSH で遠隔ログインした時にメールで通知する

<a href="http://www.usupi.org/sysad/010.html">http://www.usupi.org/sysad/010.html</a>

&gt; Vol.101 - SSH でファイアウォールを越える

<a href="http://www.usupi.org/sysad/101.html">http://www.usupi.org/sysad/101.html</a>

echo "ssh" &gt;  /var/www/html/index.html

ssh -L 1080:192.168.1.remote:80 192.168.1.remote

&gt; Vol.102 - sshd を正しく設定する

<a href="http://www.usupi.org/sysad/102.html">http://www.usupi.org/sysad/102.html</a>

&gt; Vol.247 - ssh_config を設定してSSHを便利に使う

<a href="http://www.usupi.org/sysad/247.html">http://www.usupi.org/sysad/247.html</a>

LocalForward 1080 192.168.1.remote:80

&gt; Vol.248 - SSH でVPNを実現する

<a href="http://www.usupi.org/sysad/248.html">http://www.usupi.org/sysad/248.html</a>

&gt; Vol.266 - SSHの接続を維持する

<a href="http://www.usupi.org/sysad/266.html">http://www.usupi.org/sysad/266.html</a>

&gt; Vol.218 - find を使いこなす

<a href="http://www.usupi.org/sysad/218.html">http://www.usupi.org/sysad/218.html</a>

&gt; Vol.219 - awk を少しかじってみる

<a href="http://www.usupi.org/sysad/219.html">http://www.usupi.org/sysad/219.html</a>

&gt;Vol.249 - システムのいろんな情報をかき集める

<a href="http://www.usupi.org/sysad/249.html">http://www.usupi.org/sysad/249.html</a>

&gt; Vol.250 - アラートの通知手段をいくつか試す

<a href="http://www.usupi.org/sysad/250.html">http://www.usupi.org/sysad/250.html</a>

http://www.tsugihagi.net/entry/2014/10/25/194824

&gt; Vol.251 - DHCPでアドレスを割り当てたら通知する

<a href="http://www.usupi.org/sysad/251.html">http://www.usupi.org/sysad/251.html</a>

<a href="https://centossrv.com/dhcp.shtml">https://centossrv.com/dhcp.shtml</a>
<pre class="example">yum install inotify-tools</pre>
&nbsp;

rsync オプションなど

http://webkaru.net/linux/rsync-command/

<a href="http://www.maruko2.com/mw/rsync_%E3%81%A7%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%90%8C%E6%9C%9F%EF%BC%88%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%EF%BC%89#ssh_.E3.81.A8.E7.B5.84.E3.81.BF.E5.90.88.E3.82.8F.E3.81.9B.E3.83.AA.E3.83.A2.E3.83.BC.E3.83.88.E3.83.9E.E3.82.B7.E3.83.B3.E3.81.AB.E3.82.B3.E3.83.94.E3.83.BC.E3.81.99.E3.82.8B">http://www.maruko2.com/mw/rsync_%E3%81%A7%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%90%8C%E6%9C%9F%EF%BC%88%E3%83%90%E3%83%83%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%EF%BC%89#ssh_.E3.81.A8.E7.B5.84.E3.81.BF.E5.90.88.E3.82.8F.E3.81.9B.E3.83.AA.E3.83.A2.E3.83.BC.E3.83.88.E3.83.9E.E3.82.B7.E3.83.B3.E3.81.AB.E3.82.B3.E3.83.94.E3.83.BC.E3.81.99.E3.82.8B</a>

ポート変更
<a href="http://webkaru.net/linux/change-ssh-port/">http://webkaru.net/linux/change-ssh-port/</a>

ssh コマンド
<a href="http://webkaru.net/linux/ssh-command/">http://webkaru.net/linux/ssh-command/</a>

鍵の種類
<a href="https://oshiete.goo.ne.jp/qa/8753873.html">https://oshiete.goo.ne.jp/qa/8753873.html</a>

find
<a href="https://hydrocul.github.io/wiki/commands/find.html">https://hydrocul.github.io/wiki/commands/find.html</a>
<a href="http://tea-leaves.jp/home/ja/article/1361456848">http://tea-leaves.jp/home/ja/article/1361456848</a>

awk

<a href="http://hwb.ecc.u-tokyo.ac.jp/current/applications/textprocessing/awk/awk/">http://hwb.ecc.u-tokyo.ac.jp/current/applications/textprocessing/awk/awk/</a>

&nbsp;