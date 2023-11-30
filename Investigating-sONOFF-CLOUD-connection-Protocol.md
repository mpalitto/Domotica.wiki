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