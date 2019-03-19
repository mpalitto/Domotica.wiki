### Install "screen" utility tool on the YUN
* ``opkg update''
* ``opkg install screen``

### set scripts to YUN's root directory
* log.sh - will keep a YUN local copy of the codes received
* send2HomeServer.sh - will be used by sketch to send codes to remote server via "nc" (netcat)
* conn2HomeServer.sh - will check if connection to Home Server is established if not it will provide to establish a new one
* /etc/rc.local - will start a screen session which will host the "nc" connection to the Home Server