```
alias openwrt='ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa root@192.168.1.1'
```
```

root@OpenWrt:~# cat /etc/config/network 

config interface 'loopback'
	option ifname 'lo'
	option proto 'static'
	option ipaddr '127.0.0.1'
	option netmask '255.0.0.0'

config globals 'globals'
	option ula_prefix 'fdb0:dd96:df16::/48'

config interface 'lan'
	option type 'bridge'
	option ifname 'eth0.1'
	option proto 'static'
	option netmask '255.255.255.0'
	option ip6assign '60'
	option ipaddr '192.168.1.1'

config switch
	option name 'switch0'
	option reset '1'
	option enable_vlan '1'

config switch_vlan
	option device 'switch0'
	option vlan '1'
	option ports '1 2 3 8t'

config interface 'wan'
	option proto 'static'
	option ipaddr '192.168.0.254'
	option netmask '255.255.255.0'
	option gateway '192.168.0.1'
	option dns '1.1.1.1 8.8.8.8'
	option ifname 'eth0.2'

config switch_vlan
	option device 'switch0'
	option vlan '2'
	option ports '0 8t'

config switch_vlan

root@OpenWrt:~# cat /etc/config/dhcp
config dnsmasq
    option domainneeded '1'
    option boguspriv '1'
    option filterwin2k '0'
    option localise_queries '1'
    option rebind_protection '1'
    option rebind_localhost '1'
    option local '/lan/'
    option domain 'lan'
    option expandhosts '1'
    option nonegcache '0'
    option authoritative '1'
    option readethers '1'
    option leasefile '/tmp/dhcp.leases'
    option resolvfile '/tmp/resolv.conf.auto'
    option localservice '1'

# Standard LAN devices: 200–240
config dhcp 'lan'
    option interface 'lan'
    option start '200'
    option limit '41'           # 200–240 = 41 IPs
    option leasetime '12h'
    option ignore '0'

# IoT devices tagged by MAC prefix
config tag 'iot'
    option mac 'D0:27:00:*:*:*'

# IoT pool: 100–199
config dhcp 'iot'
    option interface 'lan'
    option start '100'
    option limit '100'          # 100–199 = 100 IPs
    option leasetime '12h'
    option tag 'iot'

# Ignore DHCP on WAN
config dhcp 'wan'
    option interface 'wan'
    option ignore '1'

# Disable odhcpd DHCPv4 on LAN (optional)
config odhcpd 'odhcpd'
    option maindhcp '0'
    option leasefile '/tmp/hosts/odhcpd'
    option leasetrigger '/usr/sbin/odhcpd-update'
```