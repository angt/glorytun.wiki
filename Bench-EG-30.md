# Bench EG-30

iperf3 between 2 EG-30 (500 Mbits/sec) with Glorytun 0.0.12:

    Connecting to host 192.168.99.2, port 5201
    [  4] local 192.168.99.1 port 56980 connected to 192.168.99.2 port 5201
    [ ID] Interval           Transfer     Bandwidth       Retr  Cwnd
    [  4]   0.00-1.00   sec  59.4 MBytes   498 Mbits/sec    0   2.67 MBytes       
    [  4]   1.00-2.00   sec  56.2 MBytes   472 Mbits/sec  597   1.48 MBytes       
    [  4]   2.00-3.00   sec  58.8 MBytes   493 Mbits/sec  175   1.11 MBytes       
    [  4]   3.00-4.00   sec  57.5 MBytes   482 Mbits/sec    0   1.18 MBytes       
    [  4]   4.00-5.00   sec  57.5 MBytes   482 Mbits/sec    0   1.24 MBytes       
    [  4]   5.00-6.00   sec  57.5 MBytes   482 Mbits/sec    0   1.27 MBytes       
    [  4]   6.00-7.00   sec  57.5 MBytes   482 Mbits/sec    0   1.29 MBytes       
    [  4]   7.00-8.00   sec  57.5 MBytes   482 Mbits/sec    0   1.31 MBytes       
    [  4]   8.00-9.00   sec  57.5 MBytes   482 Mbits/sec    0   1.31 MBytes       
    [  4]   9.00-10.00  sec  57.5 MBytes   482 Mbits/sec    0   1.33 MBytes       
    - - - - - - - - - - - - - - - - - - - - - - - - -
    [ ID] Interval           Transfer     Bandwidth       Retr
    [  4]   0.00-10.00  sec   577 MBytes   484 Mbits/sec  772             sender
    [  4]   0.00-10.00  sec   575 MBytes   483 Mbits/sec                  receiver