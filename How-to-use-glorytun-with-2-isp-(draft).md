# Example for using Glorytun with dual ISP client configuration for fault tolerance and performance connectivity (draft)

In this article, i will not touch on many issues on client/server optimization, security, i will write only the basic and most necessary (important) instructions for create a tunnel connection with Glorytun with 2 ISP at the same time, nevertheless, i will describe the main points for troubleshooting and checking its performance.

## **Prepare**

Client (Router) and Server (VPS) both using Ubuntu LTE 18.04 x64, you may use other linux distro's

**Client hardware configuration:** 3 NIC, 512 Ram, 2 Ghz cpu, 32gb usb flash drive for install os, you may use old pc..
* 1 nic enp2s0 with ip 10.10.10.1 connected to lan/router
* 2 nic enp6s0 192.168.1.1 and 3 nic enp6s1 192.168.2.1 connected with ISP cable from isp router, also it's may be modems with ethernet interfaces

for best results, both of your connections with your Internet service providers should be as similar as possible, on technical characteristics like ping, bandwidth, upload/download (rx/tx) and etc, it is very important!


**Server hardware configuration:** 1 Gigabit NIC with 1 IPv4 address, 512 Ram, 1-2 Ghz cpu, 10gb ssd, based on kvm or xen or solusvm virtualizator
* 1 nic eth0 with ip 195.245.103.245 connected to internet

for best results, both of your connections with your Internet service providers should have minimal ping to your server, this is very important!


**Installation**

I assume that you have already installed the Ubuntu OS on the client and buy & prepare VPS server, configured ssh access to your client and server, if your workplace from Windows OS, better use [Bitvise SSH Client](https://www.bitvise.com/ssh-client-download) for work with ssh, and we will proceed to installation and configure Glorytun

We be use pre-compiled version of glorytun 0.2.2, for client and server, all commands need to run directly from ssh with **root** user rights

## **Server side:**

First we need check interfaces and connectivity, try this command  `ip a`

> 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000

> 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000

>    inet 195.245.103.245/24 brd 195.245.103.255 scope global eth0


we see lo is a local interface and nic interface eth0 with ip address 195.245.103.245 and state is UP

next, test connectivity with this command: `ping 8.8.4.4 -c4`
> PING 8.8.4.4 (8.8.4.4) 56(84) bytes of data.

> 64 bytes from 8.8.4.4: icmp_seq=1 ttl=46 time=17.8 ms

> 64 bytes from 8.8.4.4: icmp_seq=2 ttl=46 time=18.0 ms

> 64 bytes from 8.8.4.4: icmp_seq=3 ttl=46 time=17.9 ms

> 64 bytes from 8.8.4.4: icmp_seq=4 ttl=46 time=17.9 ms

> --- 8.8.4.4 ping statistics ---

> 4 packets transmitted, 4 received, 0% packet loss, time 3004ms

> rtt min/avg/max/mdev = 17.842/17.924/18.000/0.173 ms

all work and ready, now download glorytun binare file

`wget https://github.com/angt/glorytun/releases/download/v0.2.2/glorytun-0.2.2-x86_64-linux-musl.bin`

rename it

`mv glorytun-0.2.2-x86_64-linux-musl.bin glorytun`

make executable

`chmod +x glorytun`

**Now configuring glorytun**

first create encryption key
`./glorytun keygen > gt.key`

run glorytun with bind server ip 195.245.103.245 and port 55055 and tun0 interface (if need), i use chacha encryption, aes my client is not support, you may don't indicate port and tun interface:

`./glorytun bind 195.245.103.245 55055 dev tun0 keyfile gt.key chacha &`

after running this command, press the "**Enter**" key again, so that the Glorytun continues to run as background-process

now adding ip v4 address to tun0 interface:

`ifconfig tun0 10.0.1.1 pointopoint 10.0.1.2 up`

**also we need route traffic from glorytun tunnel (tun0) to internet (eth0):**

masqarade traffic from glorytun tunnel network to internet:

`iptables -t nat -I POSTROUTING -s 10.0.1.0/24 -o eth0 -j MASQUERADE`

accept by server input traffic from tun0 (glorytun) interface:

`iptables -I INPUT -i tun0 -j ACCEPT`

enable forwarding traffic between tun0 (glorytun) and eth0 (internet) interfaces:
```
iptables -I FORWARD -i eth0 -o tun0 -j ACCEPT
iptables -I FORWARD -i tun0 -o eth0 -j ACCEPT
```

## **Client side:**

Now, we need to configure Ubuntu OS to using 2 ISP, for this we turn to LARTC (Linux Advanced Routing & Traffic Control), there are many different articles on this topic on the Internet, i will give one worked example of this configuration

1) edit file **/etc/iproute2/rt_tables** and adding two lines about our 2 ISP in system route table, 
you may use pre-installed in Ubuntu **nano editor** for edit files, with this command:

`nano /etc/iproute2/rt_tables`

```
#
# reserved values
#
#255     local
#254     main
#253     default
#0       unspec
101      isp1   #<---------add this string to file rt_tables
102      isp2   #<---------add this string to file rt_tables
```
after edit, for save file press keyboard shortcut **Ctrl+O**, and **Ctrl+X** for exit, it's simple!


2) create this script for builds a traffic routing table:

`nano /root/dual_isp.sh`

note: you may copy & paste this script with Bitvise SSH Client from Windows OS to Ubuntu OS, directly in Nano editor window

```
#script  path: /root/dual_isp.sh
#script for dual isp connection (linux, ubuntu, debian)
#!/bin/sh
#!/bin/bash

# LAN interface
IF0="enp2s0"

# ISP interface 1
IF1="enp6s0"
# ISP interface 2
IF2="enp6s1"

# IPv4 addresses from ISP interfaces, IP1 for ISP1(IF1) and IP2 for ISP2(IF2), offered by DHCP from isp routers..
IP1="192.168.1.100"
IP2="192.168.2.100"

# gateway 1 of ISP1(IF1) 
P1="192.168.1.1"
# gateway 2 of ISP2(IF2)
P2="192.168.2.1"

# LAN netmask of LAN
P0_NET="10.10.10.0/24"
# WAN1 netmask of ISP1(IF1) 
P1_NET="192.168.1.0/24"
# WAN2 netmask of ISP2(IF2)
P2_NET="192.168.2.0/24"

#this settings from /etc/iproute2/rt_tables file
TBL1="isp1"
TBL2="isp2"

#also i recommend permanently enable ip v4 forwarding with edit file /etc/sysctl.conf 
echo "1" > /proc/sys/net/ipv4/ip_forward

ip route add $P1_NET dev $IF1 src $IP1 table $TBL1 > /dev/null 2>&1
ip route add default via $P1 table $TBL1 > /dev/null 2>&1
ip route add $P2_NET dev $IF2 src $IP2 table $TBL2 > /dev/null 2>&1
ip route add default via $P2 table $TBL2 > /dev/null 2>&1

ip route add $P1_NET dev $IF1 src $IP1 > /dev/null 2>&1
ip route add $P2_NET dev $IF2 src $IP2

#adding default gateway only with ISP1 and it's normal..
ip route add default via $P1 > /dev/null 2>&1

ip rule add from $IP1 table $TBL1 > /dev/null 2>&1
ip rule add from $IP2 table $TBL2 > /dev/null 2>&1

ip route add $P0_NET dev $IF0 table $TBL1 > /dev/null 2>&1
ip route add $P2_NET dev $IF2 table $TBL1 > /dev/null 2>&1
ip route add 127.0.0.0/8 dev lo table $TBL1 > /dev/null 2>&1
ip route add $P0_NET dev $IF0 table $TBL2 > /dev/null 2>&1
ip route add $P1_NET dev $IF1 table $TBL2 > /dev/null 2>&1
ip route add 127.0.0.0/8 dev lo table $TBL2 > /dev/null 2>&1

#masqarade local (lan) traffic to both isp, iptables rules
iptables -t nat -F POSTROUTING
iptables -t nat -A POSTROUTING -s $P0_NET -o $IF1 -j MASQUERADE
iptables -t nat -A POSTROUTING -s $P0_NET -o $IF2 -j MASQUERADE
```

after edit, for save file press keyboard shortcut **Ctrl+O**, and **Ctrl+X** for exit

then make our script executable:
`chmod +x dual_isp.sh`

and run it with this command:
`./dual_isp.sh`

**at this stage, we have completed the preparation Ubuntu OS on the client and proceed to install and configure Glorytun**

# ### soon