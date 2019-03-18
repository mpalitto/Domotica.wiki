### Install OpenSSH-client on the YUN
Arduino comes with ''dropbear'' SSH, for better performance we need the OpenSSH.
* ''cd /usr/bin'' and ''mv ssh ssh-dropbear'' and ''mv scp scp-dropbear''
* ''opkg update''
* ''opkg install openssh-client''
* ''opkg install openssh-keygen''

### Set PASSWORDLESS connection
* Generate ssh keys: ''ssh-keygen -t rsa''
* share PUB key to Home Server: ''cat /root/.ssh/id_rsa.pub | ssh root@HomeServerIP "cat >>> /root/.ssh/authorized_keys"''
