## TCPDUMP capture
```
tcpdump --interface wlxc4e9840b09a5 -nn ether host d0:27:00:07:55:fc -A
```

Interface: is the WiFi interface to which the sONOFF has connected

-nn: filter out generic messages

ether host d0:27:00:07:55:fc allows capture for the device with such MAC address

### list MAC address of connected devices to AP
```
source wifiAP-listClient.sh
```
### IPTABLES - re-direct packet or make a packet copy 
#### iptables Packet Traversal
![image](https://github.com/mpalitto/Domotica/assets/7433768/c8267acd-7983-4b12-81cd-df0aca0bf878)
![image](https://github.com/mpalitto/Domotica/assets/7433768/c07bfe43-c328-4004-8c71-f2833cba4044)
![image](https://github.com/mpalitto/Domotica/assets/7433768/2f8c4c6d-c0ec-474a-972f-d5b187ddc0ce)
![image](https://github.com/mpalitto/Domotica/assets/7433768/b6a374c7-8885-4067-a572-ca81d1ac7a4d)

#### How to forward traffic from Wifi-Interface LAN 192.168.200.0 to eth0 LAN 192.168.1.0?
Simply turn on IP forwarding by setting `net.ipv4.ip_forward = 1` in `/etc/sysctl.conf`

even if IP forwarding is enabled, Linux typically doesn’t forward packets with MAC or IP broadcast addresses between different LAN interfaces by default.

#### How do I configure Port Address Translation on a Linux device?
iptables -F; iptables -t nat -F; iptables -t mangle -F # Clear any pre-existing rules (F flush)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE   # for all packets exiting from port eth0 execute PAT
iptables -t filter -P FORWARD ACCEPT                   # enable packets to be forwarded from different interfaces

#### How do I redirect a DNS request coming from Wifi-interface to local host?
```
iptables -t nat -I PREROUTING -p udp --dport 53 -j DNAT --to 127.0.0.1:53
iptables -t nat -I PREROUTING -p tcp --dport 53 -j DNAT --to 127.0.0.1:53
```
for some reason it is not replacing the IP address???... anyway if I capture traffic on interface loopback I don't get anything

`tcpdump --interface lo -nn  -A`

taking another route by serving DNS server IP (192.168.200.1) using DHCP

#### Configure DHCP Server
##### Path to dhcpd's config file (default: /etc/dhcp/dhcpd.conf)

`DHCPDv4_CONF=/etc/dhcp/dhcpd.conf`

`#DHCPDv6_CONF=/etc/dhcp/dhcpd6.conf`

##### Path to dhcpd's PID file (default: /var/run/dhcpd.pid)
```
#DHCPDv4_PID=/var/run/dhcpd.pid
#DHCPDv6_PID=/var/run/dhcpd6.pid
```
##### Additional options to start dhcpd with.
```
#       Don't use options -cf or -pf here; use DHCPD_CONF/ DHCPD_PID instead
#OPTIONS=""
```
##### On what interfaces should the DHCP server (dhcpd) serve DHCP requests?
```
#       Separate multiple interfaces with spaces, e.g. "eth0 eth1".
INTERFACESv4="wlxc4e9840b09a5"
INTERFACESv6=""
```

assign IP-ADDR to WIFI interface: `ip addr add 192.168.200.1/24 brd + dev wlxc4e9840b09a5`

##### Configure DHCP service: `cat /etc/dhcp/dhcpd.conf`

```
##### This is a very basic subnet declaration.

subnet 192.168.200.0 netmask 255.255.255.0 {
  range 192.168.200.2 192.168.200.253;
  option subnet-mask 255.255.255.0;
  option broadcast-address 192.168.200.255;
  option routers 192.168.200.1;
  option domain-name-servers 192.168.200.1;
  authoritative;
}
```
Now I am the DNS server... and I can tell the sONOFF that I am the cloud server...

Here a [DNS Server using NodeJS](https://www.alibabacloud.com/knowledge/alicloudtop/write-a-dns-server-with-node-js) 

here is the TCPDUMP capture that shows success:
```
14:57:04.531085 IP 192.168.200.3.4096 > 192.168.200.1.53: 37664+ A? eu-disp.coolkit.cc. (36)
E..@......)O...........5.,Ce. ...........eu-disp.coolkit.cc.....
14:57:04.537706 IP 192.168.200.1.53 > 192.168.200.3.4096: 37664 1/0/0 A 192.168.200.1 (52)
E..P..@.@.s..........5...<w.. ...........eu-disp.coolkit.cc..............X......
14:57:04.542380 IP 192.168.200.3.17872 > 192.168.200.1.443: Flags [S], seq 6518, win 5840, options [mss 1460], length 0
```
As we can see:
* `...200.3` (sONOFF) requests IP address for `eu-disp.coolkit.cc`
* the DNS server `...200.1` replies sending it own IP address `...200.1`
* sONOFF sends a request to `...200.1` at port `443`/HTTPS

#### start HTTP/HTTPS server


---------------------------------------------------------------
## RUN PROXY
```
source run-serverJS.sh

listening HTTPS on port 8181
listening HTTP on port 8000
listening WS on port 8888
listening CMD on port 9999

```
# WORK ALREADY DONE by SOMEONE ELSE
[control sONOFF switch without frmware upgrade](https://blog.ipsumdomus.com/sonoff-switch-complete-hack-without-firmware-upgrade-1b2d6632c01)
# COLPO DI SCENA
According to [DIY sONOFF 4 Developers](https://sonoff.tech/diy-developer/), it would be possible to set a sONOFF device into DIY mode.

In this DIY mode the sONOFF device will broadcast its presence on the LAN and eventually will respond when interrogated about its services (Multicast DNS).

**Multicast Messaging**: Devices on the network periodically send out multicast messages to announce their presence, the devices receiving the message can update a local table containing IP address and domain name associated. A generic device can also send a queru and inquire about the identities of other devices in the LAN. These messages are sent to a specific multicast address and port (224.0.0.251 for IPv4 or FF02::FB for IPv6 on port 5353) that all devices within the same network listen to.

An APP wishing to discover all sONOFF devices in its LAN can query for devices with service type **_ewelink._tcp** through the DNS PTR query.

Normally the Multicast-DNS use multicast address and port (224.0.0.251 for IPv4 or FF02::FB for IPv6 on port 5353)

the default port for all packet I see from TCPDUMP capture have port n. 8081

Some interesting information can be found [Tasmota](https://tasmota.github.io/docs/Sonoff-DIY/)