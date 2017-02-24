|HOST-NAME|NIC|接続形態|IP-ADDRESS|
|---|---|---|---|
|HOST1|eth0|ブリッジ|192.168.1.102|
|HOST2|eth0|ブリッジ|192.168.1.101|
||eth1|内部ネットワーク|192.168.10.1|
|HOST3|eth0|内部ネットワーク|192.168.10.2|
|HOST4|eth0|ブリッジ|192.168.1.202|
|HOST5|eth0|ブリッジ|192.168.1.201|
||eth1|内部ネットワーク|192.168.200.1|
|HOST6|eth0|内部ネットワーク|192.168.200.2|
|INTERNET-GATEWAY|-|-|192.168.1.1|

# HOST1
### 設定ファイル
```
[HOST1]# cat /etc/resolv.conf
nameserver 192.168.100.254

[HOST1]# cat /etc/sysconfig/network-scripts/route-eth0
192.168.200.0/24 via 192.168.1.201 dev eth0
192.168.100.0/24 via 192.168.1.101 dev eth0

[HOST1]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=HOST1
GATEWAY=192.168.1.1
```
### 設定確認
```
[HOST1]# route
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.10.0    192.168.1.101   255.255.255.0   UG    0      0        0 eth0
192.168.200.0   192.168.1.201   255.255.255.0   UG    0      0        0 eth0
192.168.1.0     *               255.255.255.0   U     0      0        0 eth0
192.168.122.0   *               255.255.255.0   U     0      0        0 virbr0
link-local      *               255.255.0.0     U     1002   0        0 eth0
default         192.168.1.1     0.0.0.0         UG    0      0        0 eth0
```

# HOST2
### 設定ファイル
```
[HOST2]# cat /etc/resolv.conf
nameserver 192.168.100.254

[HOST2]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=HOST2
GATEWAY=192.168.1.1

[HOST2]# cat /etc/sysconfig/iptables
*nat
:PREROUTING ACCEPT [55:3819]
:POSTROUTING ACCEPT [1:71]
:OUTPUT ACCEPT [1:71]
-A POSTROUTING -s 192.168.10.0/24 -o eth0 -j MASQUERADE
COMMIT
*filter
:INPUT ACCEPT [4:305]
:FORWARD ACCEPT [5723:5274416]
:OUTPUT ACCEPT [1:71]
COMMIT
```
### 設定確認
```
[HOST2]# iptables -t nat -n -L
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  192.168.10.0/24     0.0.0.0/0           
MASQUERADE  all  --  192.168.1.0/24      0.0.0.0/0   

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination

[HOST2]# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.200.0   192.168.1.201   255.255.255.0   U     0      0        0 eth0
192.168.1.0     *               255.255.255.0   U     0      0        0 eth0
192.168.10.0    *               255.255.255.0   U     0      0        0 eth1
192.168.122.0   *               255.255.255.0   U     0      0        0 virbr0
link-local      *               255.255.0.0     U     1002   0        0 eth0
link-local      *               255.255.0.0     U     1003   0        0 eth1
default         192.168.1.1     0.0.0.0         UG    0      0        0 eth0
```

# HOST3
### 設定ファイル
```
[HOST3]# cat /etc/resolv.conf
nameserver 192.168.100.254

[HOST3]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=HOST3
GATEWAY=192.168.10.1

```
### 設定確認
```
[root@dojo03 デスクトップ]# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.10.0    *               255.255.255.0   U     0      0        0 eth0
192.168.122.0   *               255.255.255.0   U     0      0        0 virbr0
link-local      *               255.255.0.0     U     1002   0        0 eth0
default         192.168.10.1    0.0.0.0         UG    0      0        0 eth0
```

# HOST4
### 設定ファイル
```
[HOST4]# cat /etc/resolv.conf
nameserver 192.168.100.254

[HOST4]# cat /etc/sysconfig/network-scripts/route-eth0
192.168.200.0/24 via 192.168.1.201 dev eth0
192.168.100.0/24 via 192.168.1.101 dev eth0

[HOST4]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=HOST4
GATEWAY=192.168.1.1
```
### 設定確認
```
[HOST4]# route
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.10.0    192.168.1.101   255.255.255.0   UG    0      0        0 eth0
192.168.200.0   192.168.1.201   255.255.255.0   UG    0      0        0 eth0
192.168.1.0     *               255.255.255.0   U     0      0        0 eth0
192.168.122.0   *               255.255.255.0   U     0      0        0 virbr0
link-local      *               255.255.0.0     U     1002   0        0 eth0
default         192.168.1.1     0.0.0.0         UG    0      0        0 eth0
```

# HOST5
### 設定ファイル
```
[HOST5]# cat /etc/resolv.conf
nameserver 192.168.100.254

[HOST5]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=HOST5
GATEWAY=192.168.1.1

[HOST5]# cat /etc/sysconfig/iptables
*nat
:PREROUTING ACCEPT [55:3819]
:POSTROUTING ACCEPT [1:71]
:OUTPUT ACCEPT [1:71]
-A POSTROUTING -s 192.168.200.0/24 -o eth0 -j MASQUERADE
COMMIT
*filter
:INPUT ACCEPT [4:305]
:FORWARD ACCEPT [5723:5274416]
:OUTPUT ACCEPT [1:71]
COMMIT
```
### 設定確認
```
[HOST5]# iptables -t nat -n -L
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  192.168.200.0/24     0.0.0.0/0           
MASQUERADE  all  --  192.168.1.0/24      0.0.0.0/0   

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination

[HOST5]# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.200.0   192.168.1.201   255.255.255.0   U     0      0        0 eth0
192.168.1.0     *               255.255.255.0   U     0      0        0 eth0
192.168.10.0    192.168.1.101   255.255.255.0   U     0      0        0 eth1
192.168.122.0   *               255.255.255.0   U     0      0        0 virbr0
link-local      *               255.255.0.0     U     1002   0        0 eth0
link-local      *               255.255.0.0     U     1003   0        0 eth1
default         192.168.1.1     0.0.0.0         UG    0      0        0 eth0
```

# HOST6
### 設定ファイル
```
[HOST6]# cat /etc/resolv.conf
nameserver 192.168.100.254

[HOST6]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=HOST3
GATEWAY=192.168.200.1

```
### 設定確認
```
[root@dojo06 デスクトップ]# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.200.0   *               255.255.255.0   U     0      0        0 eth0
192.168.122.0   *               255.255.255.0   U     0      0        0 virbr0
link-local      *               255.255.0.0     U     1002   0        0 eth0
default         192.168.200.1   0.0.0.0         UG    0      0        0 eth0
```
