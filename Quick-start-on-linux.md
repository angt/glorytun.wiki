#### Quick start on Linux

Server:

    # sysctl -w net.ipv4.ip_forward=1
    # DEV=$(ip route | sed -n 's/.*default.*dev \([^ ]\+\).*/\1/p')
    # iptables -t nat -A POSTROUTING -s 192.168.99.0/24 -o ${DEV} -j MASQUERADE
    # glorytun daemon listener dev glorytun 2> gt.log
    tun name: glorytun
    new secret key: SERVER_KEY
    # ip addr add 192.168.99.2 peer 192.168.99.1 dev glorytun
    # ip link set glorytun up
    
Client:

    # echo SERVER_KEY > server.key
    # glorytun daemon dev glorytun host SERVER_IP keyfile server.key 2> gt.log
    tun name: glorytun
    # ip addr add 192.168.99.1 peer 192.168.99.2 dev glorytun
    # ip link set glorytun up
    # ip route save > route.old
    # ip route add SERVER_IP $(ip route | sed -n 's/.*default \(.*\)/\1/p')
    # ip route replace default via 192.168.99.2 dev glorytun