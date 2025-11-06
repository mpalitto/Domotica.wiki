OBJECTIVE:
sONOFF cloud server and APP are very useful for operating the relay using WIFI, but it would be nice to operate the relay through WIFI even when connection to the internet is not available.
The idea is to replace the cloud server with a local one without the sONOFF relay knowing it.

PROBLEM:
The relays during setup time get the address of the cloud server to connect to.
when the sONOFF is turned on, it connects to the WIFI network and then will attempt to connect to the cloud server. If not connection to the cloud server is successful, the relay cannot be operated using WIFI.

SOLUTION:
* use local DNS and IPTABLES to redirect received traffic to local address and port.
* have a local server running on the Linux SBC to serve the sONOFF and give a local interface to switch the relay.
* In order to keep the cellphone functionality in case of internet connection  availabilty, the Proxy can pretend to be the sONOFF device and connect to the cloud server. This will allow the cloud server to send command which the Proxy will forward to the sONOFF of interest, when sONOFF sends status to Proxy server (local) it will forward it to the cloud server.

SERVER IMPLEMENTATION:
ANALISYS:
the following link shows the protocol between the cloud server and the sONOFF device:
http://blog.nanl.de/2017/05/sonota-flashing-itead-sonoff-devices-via-original-ota-mechanism/

from which we can identify 4 phases:
1. DISPATCH
2. WEBSOCKET
3. REGISTRATION
4. COMMANDS
```
Device Registration Flow:
┌─────────────┐
│   OFFLINE   │  Initial state
└──────┬──────┘
       │ dispatch request
┌──────▼──────┐
│   DISPATCH  │  Getting cloud server
└──────┬──────┘
       │ WebSocket opens
┌──────▼──────┐
│WS-CONNECTED │  Connected, sending registration
└──────┬──────┘
       │ send register message
┌──────▼──────┐
│ REGISTERED  │  Waiting for registration response
└──────┬──────┘
       │ registration success
┌──────▼──────┐
│   ONLINE    │  Fully operational
└──────┬──────┘
       │ connection lost
┌──────▼──────┐
│   OFFLINE   │  Disconnected
└─────────────┘
       │ auto-reconnect
       └─────► (back to DISPATCH or WS-CONNECTED)
```
Architecture: 

The proxy creates TWO separate WebSocket connections:

Device ←→ Proxy (local connection)

Device uses proxyAPIKey
Proxy handles protocol messages (register, date, query)
Proxy responds to device directly and provides a cmd-line interface to send on/off commands

If cloud server is availble once device is connected to proxy:
Proxy ← connects → Cloud (on behalf of device)

Proxy PRETENDS to BE the device
Proxy uses device's ORIGINAL apikey
Proxy sends date requests every 33 minutes (mimics device keepalive)
Proxy forwards state updates from device to cloud
Proxy forwards commands from cloud to device

So the flow is:

```
Device Protocol Messages (date, query):
Device → Proxy: "date request with proxyAPIKey"
Proxy → Device: "date response with proxyAPIKey"
Proxy also independently sends its own date requests to cloud (as if it were the device, with device apikey)
Cloud → Proxy: "date response with cloud apikey"
Proxy doesn't forward this to device (it's for the cloud connection keepalive)

Device State Updates:
Device → Proxy: "update switch=on with proxyAPIKey"
Proxy → Device: "ACK with proxyAPIKey"
Proxy → Cloud: "update switch=on with device apikey" (PROXIED - apikey changed)
Cloud → Proxy: "ACK with cloud apikey"
Proxy doesn't forward cloud ACK to device (device already got its ACK)

Cloud Commands: User sends command via app
Cloud → Proxy: "update switch=off with cloud apikey"
Proxy → Device: "update switch=off with proxyAPIKey" (PROXIED - apikey changed)
Device → Proxy: "ACK with proxyAPIKey"
Proxy → Cloud: "ACK with cloud apikey" (PROXIED - apikey changed)
```
The solution requires implementing a clear boundary where device date requests are intercepted and responded to locally, while maintaining a separate cloud connection for essential periodic updates.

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
