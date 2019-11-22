Right now the RF receiver is implemented using and Arduino YUN...
The idea is to replace it with a ESP12 nodeMCU which is much less expensive and could be cloned. Having more receivers spread out in the home could in theory give better reception.
ESP12 could also work in wireless mesh overcoming possible WIFI signal blackout areas.


MULTIPLE RECEIVERs:
I am envisioning that each receiver would sign its code when transmitting the code to the server over socket.
In this way if the code has been already served by the server and the same code comes from a different receiver, it could be ignored.
The other thing I would implement is a sync between receivers so that they could also timestamp their code and that would be taken in account 4 deciding whether to serve or not the code.

SYNC IMPLEMENTATION:
The idea is to have the Linux server broadcast a UDP packet containing a counter value representing milliseconds... each receiver upon receiving UDP timing packet update their own counter with same value.
This could be repeated every few seconds.

SOCKETs:
there will be on Linux Server a TCP socket for each receiver that connects to the server for receiving the codes.
Once the new receiver connects to Linux Server, the Linux Server will initiate a UDP connection to the receiver. In this case the Linux Server will be the client for the UDP connection and the RECEIVER will be the UDP socket server.
This will allow the Linux Server (client) to send a broadcast UDP message to the receivers.

Linux server sending broadcast UDP packet (datagram):
```node
var dgram = require('dgram');
var message = new Buffer("Some bytes");
var client = dgram.createSocket("udp4");
client.setBroadcast(true);
client.send(message, 0, message.length, PORTnumber, "192.168.1.255");
```
NODEMCU UDP SERVER:
http://esp8266tutorials.blogspot.com/2016/10/esp8266-udp-server-example.html