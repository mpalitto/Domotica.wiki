OBJECTIVE:
sONOFF cloud server and APP are very useful for operating the relay using WIFI, but it would be nice to operate the relay through WIFI locally, even when connection to the internet is not available.
The idea is to replace the cloud server with a local one without the sONOFF relay knowing it.

PROBLEM:
The relays during setup time get the address of the cloud server to connect to.
when the sONOFF is turned on, it connects to the WIFI network and then will attempt to connect to the cloud server. If not connection to the cloud server is successful, the relay cannot be operated using WIFI.

SOLUTION:
* use local DNS and IPTABLES (replaced by NFTables) to redirect received traffic to local address and port.
* have a local server running on the Linux SBC to serve the sONOFF and give a local interface to switch the relay.
* In order to keep the cellphone functionality in case of internet connection  availability, the Proxy can pretend to be the sONOFF device and connect to the cloud server. This will allow the cloud server to send command which the Proxy will forward to the sONOFF of interest, when sONOFF sends status to Proxy server (local) it will forward it to the cloud server.
```
================================================================================
SONOFF LOCAL CONTROL PROJECT - DNS REDIRECTION SETUP
================================================================================

PROJECT OVERVIEW:
-----------------
This project enables local control of Sonoff smart devices by intercepting their
DNS requests and redirecting them to a local eWeLink proxy server. This prevents
the devices from reaching the external Coolkit cloud while allowing the local 
proxy to bridge the communication.

ARCHITECTURE:
-------------
1. Main Router (DHCP Server)
   └── Points all network clients to this Rock64 (192.168.1.11) Linux Box as the DNS Server (dnsmasq).

2. Linux DNS Server (Single machine running all services)
   ├── Primary System DNS  (listening on Port 53).
   │   └── (resolv.conf) -> Points to External DNS (e.g., 1.1.1.1). Used by the eWeLink Proxy to find the REAL cloud server IPs.
   │   └──  dnsmasq.conf -> Points to External DNS for all queries from generic devices
   │ 
   ├── nftables Rules -> "The Traffic Cop".
   │   └── Identifies Sonoff MAC addresses (d0:27:00:*) and forces their DNS traffic (port 53) to Port 5555.
   │
   ├── Secondary Redirected dnsmasq (listening on Port 5555) -> "The Liar".
   │   └── Uses 'address=' rules to reply to sONOFF devices making DNS requests to get Coolkit domains IP addresses with --> 192.168.1.11.
   │
   └── eWeLink Proxy Server (Port 8888) -> "The Middleman".
       └── Receives redirected device traffic and forwards it to the real cloud.


SPLIT-BRAIN DNS LOGIC:
----------------------
To avoid a loop, the same domain must resolve to two different places:
1. For Sonoff Devices: eu-disp.coolkit.cc -> 192.168.1.11 (Local Proxy)
2. For the Proxy App:  eu-disp.coolkit.cc -> 52.57.6.180 (Real Internet IP)

This is achieved by keeping the domain OUT of /etc/hosts and defining it
strictly within the dnsmasq instance listening on port 5555.



SONOFF TRAFFIC FLOW (INTERCEPTED):
----------------------------------
Sonoff Device (MAC: d0:27:00:xx:xx:xx)
  ↓ (DNS query for eu-disp.coolkit.cc)
nftables redirect rule
  ↓ (Intercepted and sent to Local Port 5555)
Secondary dnsmasq instance
  ↓ (Responds with 192.168.1.11 Local eWeLink Proxy IP)
Sonoff connects to Local eWeLink Proxy IP (Port 443 DISPATCH and Port 8081 Websocket)



PROXY/GENERIC TRAFFIC FLOW (SYSTEM):
------------------------------------
eWeLink Proxy / Local System
  ↓ (DNS query for eu-disp.coolkit.cc)
System Resolver (/etc/resolv.conf)
  ↓ (Bypasses nftables redirect)
External DNS Server (1.1.1.1)
  ↓ (Responds with REAL Cloud IP)
Proxy successfully connects to WAN to forward device data.
================================================================================
```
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
