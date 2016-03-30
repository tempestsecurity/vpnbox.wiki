A simple transfer speed test using various setups from the vpnbox suite
=======================================================================

To perform the tests two laptops were used with the following specs:

Laptop 1
--------

Intel Corporation 5 series/3400 series chipset family  
Realtek semiconductor Co., Ltd. RTL8111/6168/8411 PCI Express Gigabit Ethernet Controller (Rev 03)  
4Gb RAM Memory  
Intel core i3 m3700@2.40 GHz; 4 dual core CPUs  
GNU/Linux 3.18.7-vs2.3.7.4 x86_64

Laptop 2
--------
Intel Corporation 6 series/c200 series chipset family  
Realtek semiconductor Co., Ltd. TRL8111/8168/8411 PCI Express Gigabit Ethernet Controller (Rev 06)  
4Gb Ram Memory  
Intel core i5-2450@2.50 GHz; 4 dual core CPUs  
GNU/Linux 3.18.7-vs2.3.7.4 x86_64

All results were reported using the iperf program with the following commands:

Laptop 1
--------

>    `iperf -s` or `iperf -s -u`

Laptop 2
--------

>    `iperf -c 192.168.33.1 -i1`  
>    `iperf -c 192.168.33.1 -i1 -F rand.dat`  
>    `iperf -c 192.168.33.1 -i1 -u -b1000M`  
>    `iperf -c 192.168.33.1 -i1 -u -b1000M -F rand.dat`  

To create a baseline for the vpnbox tests, a test was performed using a gigabit switch with the following results:

iperf (TCP): 788 Mbits/s  
iperf (UDP): 808 Mbits/s;  0,61% packets lost

<table>
  <tr>
    <th></th>
    <th>Applications<br></th>
    <th>iperf (TCP)<br>(Mbits/s)</th>
    <th colspan="2">iperf (UDP)<br>(Mbits/s)  | % loss</th>
  </tr>
  <tr>
    <td rowspan="6">tcplisten<br>tcpconnect<br></td>
    <td>[[tapio|MinimalVpnWithTapio]]</td>
    <td align="right">664</td>
    <td align="right">777</td>
    <td align="right">4.20</td>
  </tr>
  <tr>
    <td>+[[compressbox|CompressingVpnWithTapio]] (Compressible data)<br></td>
    <td align="right">1120</td>
    <td align="right">811</td>
    <td align="right">0.28</td>
  </tr>
  <tr>
    <td>+[[compressbox|CompressingVpnWithTapio]] (Non compressible data)</td>
    <td align="right">670</td>
    <td align="right">756</td>
    <td align="right">5.80</td>
  </tr>
  <tr>
    <td>+[[secretbox|SecureVpnWithTapio]]</td>
    <td align="right">684</td>
    <td align="right">743</td>
    <td align="right">7.50</td>
  </tr>
  <tr>
    <td>+[[both|SecureCompressingVpnWithTapio]] (Compressible data)<br></td>
    <td align="right">1010</td>
    <td align="right">810</td>
    <td align="right">0.40</td>
  </tr>
  <tr>
    <td>+[[both|SecureCompressingVpnWithTapio]] (Non compressible data)</td>
    <td align="right">586</td>
    <td align="right">653</td>
    <td align="right">19.00</td>
  </tr>
  <tr>
    <td rowspan="6">udplisten<br>udpconnect<br></td>
    <td>[[tapio|MinimalVpnWithTapio]]</td>
    <td align="right">675</td>
    <td align="right">666</td>
    <td align="right">18.00</td>
  </tr>
  <tr>
    <td>+[[compressbox|CompressingVpnWithTapio]] (Compressible data)</td>
    <td align="right">885</td>
    <td align="right">512</td>
    <td align="right">37.00</td>
  </tr>
  <tr>
    <td>+[[compressbox|CompressingVpnWithTapio]] (Non compressible data)</td>
    <td align="right">620</td>
    <td align="right">423</td>
    <td align="right">48.00</td>
  </tr>
  <tr>
    <td>+[[secretbox|SecureVpnWithTapio]]</td>
    <td align="right">621</td>
    <td align="right">385</td>
    <td align="right">51.00</td>
  </tr>
  <tr>
    <td>+[[both|SecureCompressingVpnWithTapio]] (Compressible data)</td>
    <td align="right">741</td>
    <td align="right">510</td>
    <td align="right">36.00</td>
  </tr>
  <tr>
    <td>+[[both|SecureCompressingVpnWithTapio]] (Non compressible data)</td>
    <td align="right">548</td>
    <td align="right">356</td>
    <td align="right">56.00</td>
  </tr>
</table>