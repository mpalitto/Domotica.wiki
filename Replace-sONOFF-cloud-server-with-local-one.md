OBJECTIVE:
sONOFF cloud server and APP are very useful for operating the relay using WIFI, but it would be nice to operate the relay through WIFI even when connection to the internet is not available.
The idea is to replace the cloud server with a local one without the sONOFF relay knowing it.

PROBLEM:
The relays during setup time get the address of the cloud server to connect to.
when the sONOFF is turned on, it connects to the WIFI network and then will attempt to connect to the cloud server. If not connection to the cloud server is successful, the relay cannot be operated using WIFI.

SOLUTION:
* have all sONOFF connect to custom WIFI AP which is implemented by using a low cost Linux board and a WIFI usb adapter.
* use IPTABLES to redirect received traffic to local address and port.
* have a local server running on the Linux board to serve the sONOFF and give a local interface to switch the relay.
* In order to keep the cellphone functionality in the case of available internet connection, we can simulate the sONOFF client and connect to the cloud server. This will allow the cloud server to send command which we can then forward to the sONOFF of interest, when sONOFF sends status to server (local) we forward it to the cloud server.

SERVER IMPLEMENTATION:
ANALISYS:
the following link shows the protocol between the cloud server and the sONOFF device:
http://blog.nanl.de/2017/05/sonota-flashing-itead-sonoff-devices-via-original-ota-mechanism/

from which we can identify 4 phases:
1. DISPATCH
2. WEBSOCKET
3. REGISTRATION
4. COMMANDS

PHASE 1: DISPATCH
sONOFF send a POST HTTPS request to eu-disp.coolkit.cc
from which receives the IP and PORT for the WebSocket (WS) server.

PHASE 2: Establish WS connection
according to the websocket standard.

PHASE 3: REGISTRATION
Once the WS is established, a sequence of WS messages are exchanged to register the sONOFF device with the server (see above link for details)

PHASE 4: COMMANDS
in this state the sONOFF device is waiting for commands from server, and sending periodic state updates.

API KEYs MANAGEMENT:

Proxy acts as LOCAL cloud server replacement:

Device ↔ Proxy: Uses proxyAPIKey (local control, works without internet)
Proxy ↔ Cloud: Uses device's original apikey (optional, only if internet available)
```
INITIAL CONNECTION (with internet):
1. Device → Proxy (register): "apikey": "b1a4c170..." (device's original)
2. Proxy stores device's original apikey → cmd file
3. Proxy → Device (register response): "apikey": "94ac51e5..." (proxyAPIKey)
4. Device switches to proxyAPIKey for all future messages
5. Device → Proxy (date/update/query): "apikey": "94ac51e5..." (proxyAPIKey)
6. Proxy → Device (responses): "apikey": "94ac51e5..." (proxyAPIKey)

PROXY → CLOUD (optional, separate):
7. Proxy → Cloud (register): "apikey": "b1a4c170..." (device's original apikey)
8. Cloud → Proxy: "apikey": "94ac51e5..." (cloud's apikey, might be different)
9. Proxy ↔ Cloud: Uses cloud's apikey for heartbeats

AFTER PROXY RESTART (no internet):
1. Device → Proxy (register): "apikey": "94ac51e5..." (proxyAPIKey)
2. Proxy accepts it (local control works!)
3. No cloud connection needed

AFTER PROXY RESTART (with internet):
1. Device → Proxy (register): "apikey": "94ac51e5..." (proxyAPIKey)
2. Proxy accepts it (local control works)
3. Proxy → Cloud: Uses device's original apikey from cmd file
4. Both local and remote control work
```

CONSIDERATIONs:
Since we want to use the same LINUX computer for DISPATCH server and for WS server, we need to necessarily use 2 different ports for the 2 servers.
DISPATCH uses port 443 or 8080 depending on the sONOFF version.
We can then use 8080 for the local DISPATCH server, thus using IPTABLES  we need to redirect ports 443 and 8080 to local port 8080.
Our local server will then give the IP address of the local Linux computer and the PORT (for example 8888) where we have our WS server listening.
### iptables.rules.sh
```
# iptables.rules.sh
#
# Utilizing the Linux box as a proxy for sONOFF devices to connect to the cloud eWeLink server.
# The box operates as an access point (AP) where each sONOFF device connects through the "enxc..." interface.
# The AP is linked to the LAN via eth0.

# This rule substitutes the source IP address with the IP address of the Linux box for incoming packets from sONOFF devices.
# These packets undergo modification with source IP address replacement using Network Address Translation (NAT).
# MASQUERADE, a variant of Source NAT (SNAT) for dynamic IP addresses, is employed.
# If the Linux Box has a static IP address, it should be substituted with:
# iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to 192.168.1.77 ???
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# For sONOFF devices using the HTTPS protocol on port 443 to connect to the cloud server,
# this rule redirects such packets to the local Nodejs Proxy server listening on port 8080.
# Legacy sONOFF devices using HTTP protocol and port 8080 to connect to the cloud server do not require redirection.
iptables -t nat -I PREROUTING -i enxc4e9840b09a5 -p tcp --dport 443 -j REDIRECT --to-port 8080

# Save the iptables rules to /etc/network/iptables.rules for persistence.
iptables-save > /etc/network/iptables.rules

```
For each sONOFF connection we will need to store the deviceID. On 1st use of each deviceID we can associate a device name that can be used for easier reference.
The association can be stored in a file. 

For each sONOFF a status must be maintained in memory.

Each sONOFF have settings that can be changed like the PowerON state and timers.
These will need to be stored in file.

A regular socket will be used to get commands from command-line.

## TROUBLESHOOTING
* rock64 (192.168.1.11) is working as  Access Point.
* A power sONOFF is connected with MAC: d0:27:00:07:55:fc (given by wifiAP-listClient.sh)
* Monitor packets to/from sONOFF device `tcpdump --interface wlxc4e9840b09a5 -nn ether host d0:27:00:07:55:fc -A`

```
tcpdump: Initiates the packet capturing process.
--interface wlxc4e9840b09a5: Specifies the network interface to listen on, in this case, "wlxc4e9840b09a5."
-nn: These options disable DNS resolution (-n) and service name resolution (-nn), displaying numerical values instead of resolving them to names.
ether host d0:27:00:07:55:fc: Specifies to filter and capture only the Ethernet packets where the source or destination MAC address matches "d0:27:00:07:55:fc."
-A: This flag prints the packet data in ASCII, displaying the packet contents in a more readable format.
```
* Press on the sONOFF physical button to turn RELAY off
* follows the packets capture
```
10:46:09.092310 IP 192.168.1.145.21248 > 18.196.59.155.8081: Flags [P.], seq 25405850:25406029, ack 3708434714, win 4820, length 179
E....o............;.S........
9.P...]...........{
"userAgent":"device",
"apikey":"57f28e88-bc59-44b3-a68e-7bc7fc93009c",
"deviceid":"100003ac56",
"action":"update",
"params":{
"switch":"off",
"power":"0",
"rssi":-65
}
}
10:46:09.119038 IP 18.196.59.155.8081 > 192.168.1.145.21248: Flags [P.], seq 1:86, ack 179, win 56575, length 85
E..}'v@.5..m..;.......S..
9....MP........S{"error":0,"deviceid":"100003ac56","apikey":"57f28e88-bc59-44b3-a68e-7bc7fc93009c"}
10:46:09.178812 IP 192.168.1.145.21248 > 18.196.59.155.8081: Flags [.], ack 86, win 4735, length 0
E..(.p............;.S......M.
9oP...W...
```

From which we can deduce:
1. sONOFF IP Address: 192.168.1.145
2. Cloud IP Address and Port: 18.196.59.155.8081
