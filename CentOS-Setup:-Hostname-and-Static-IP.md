## Set Hostname
To set the hostname on Red Hat Enterprise Linux or CentOS, run the following as root: `hostnamectl set-hostname <new_hostname>`, then log out and log back in (or reboot).

## Configure Static IP
To set up a static IP on CentOS, do the following as root:

0. Run `ifconfig`, and note the interface you are connected to. (In my case, it's **ens192**).

1. Edit the file `/etc/sysconfig/network-scripts/ifcfg-<interface name>` to edit or add the following values:

```
BOOTPROTO=none
ONBOOT=yes
IPADDR=<IP Address>
PREFIX=<Subnet Mask Size>
GATEWAY=<Default Gateway>
DNS1=<DNS Server>
```
Additionally, to specify a Search Domain, add the line `DOMAIN=<search.domain>`

As a more concrete example, if you were setting up a static IP of 192.168.1.140 on the network 192.168.1.128/25, with a default gateway of 192.168.1.129, and Cloudflare's `1.1.1.1` DNS server, and the search domain `example.local`, you would want to use the following values:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=192.168.1.140
PREFIX=25
GATEWAY=192.168.1.129
DNS1=1.1.1.1
DOMAIN=example.local
```
2. Restart the network service with `systemctl restart network`.