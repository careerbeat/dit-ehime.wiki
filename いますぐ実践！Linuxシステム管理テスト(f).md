[Dさん]
```
PermitRootLogin yes
PermitRootLogin no
```
[Fさん]
```
server1,1343363124,30,/video.php
server2,1343363110,20,/profile.php
server3,1343363115,7,/login.php
server1,1343363105,8,/profile.php
server2,1343363205,35,/profile.php
server2,1343363110,20,/profile.php
server3,1343363205,30,/login.php
server4,1343363225,12,/video.php
server1,1343363265,7,/video.php
```
[Iさん]
```
# cat /etc/hosts.allow
in.telnetd : ALL : spawn (/usr/bin/logger -i -p auth.info \%d\: allow case) &

# cat /etc/hosts.deny
in.telnetd : ALL : spawn (/usr/bin/logger -i -p auth.info \%d\: deny case) &
```
[Kさん]
```
# tail -n 1 /etc/rsyslog.conf
*.notice /var/log/notice

# logger -p ftp.crit Dive
# logger -p tcp.warn Windows
# logger -p rsyslog.alert Cheap
# logger -p local8.alert Long
# logger -p security.err ni
# logger -p ftp.debug CentOS
# logger -p *.warn he
# logger -p security.alert Deep
# logger -p ssh.warn wo
# logger -p mail.warn Linux
# logger -p demon.crit Drive
```
[Lさん]
```
$ cat exampleLog.sh 
#!/bin/bash

infolog() {
  msg=$1
  logger $msg
}

infolog '@Tokyo'
```
```
$ ./exampleLog.sh　@Osaka
```