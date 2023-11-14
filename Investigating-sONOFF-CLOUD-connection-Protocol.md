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



