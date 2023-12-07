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

#### How to forward traffic from Wifi-Interface LAN 192.168.100.0 to eth0 LAN 192.168.1.0?
Simply turn on IP forwarding by setting `net.ipv4.ip_forward = 1` in `/etc/sysctl.conf`

even if IP forwarding is enabled, Linux typically doesn’t forward packets with MAC or IP broadcast addresses between different LAN interfaces by default.

#### How do I redirect a DNS request coming from Wifi-interface to local host?
```
iptables -t nat -A OUTPUT -p udp --dport 53 -j DNAT --to 127.0.0.1:53
iptables -t nat -A OUTPUT -p tcp --dport 53 -j DNAT --to 127.0.0.1:53
```
 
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