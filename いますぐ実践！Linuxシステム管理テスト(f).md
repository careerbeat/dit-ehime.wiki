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