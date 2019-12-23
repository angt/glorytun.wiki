# Example for using Glorytun with dual ISP client configuration (draft)

In this article, i will not touch on many issues on client/server optimization, security, i will write only the basic and most necessary (important) instructions for create a tunnel connection with glorytun with two ISP at the same time and checking its performance.

**Prepare**

Client (Router) and Server (VPS) using Ubuntu LTE 18.04 x64, you may use other linux distro's

**Client hardware configuration:** 3 NIC, 512 Ram, 2 Ghz cpu, 32gb usb flash drive for install os, you may use old pc..
* 1 nic enp2s0 with ip 10.10.10.1 connected to lan/router
* 2 nic enp6s0 192.168.1.1 and 3 nic enp6s1 192.168.2.1 connected with ISP cable from isp router

for best results, both of your connections with your Internet service providers should be as similar as possible, on technical characteristics like ping, bandwidth, upload/download (rx/tx) and etc, it is very important!


**Server hardware configuration:** 1 Gigabit NIC, 512 Ram, 1-2 Ghz cpu, 10gb ssd

for best results, both of your connections with your Internet service providers should have minimal ping to your server, this is very important!
