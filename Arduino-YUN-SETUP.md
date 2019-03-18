# Install OpenSSH-client on the YUN
Arduino comes with ''dropbear'' SSH, for better performance we need the OpenSSH.
* ''cd /usr/bin'' and ''mv ssh ssh-dropbear'' and ''mv scp scp-dropbear''
* ''opkg update''
* ''opkg install openssh-client''
* ''opkg install openssh-keygen''
