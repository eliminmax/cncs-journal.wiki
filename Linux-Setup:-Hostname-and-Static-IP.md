# Set Hostname

Run `# hostnamectl set-hostname <new_hostname>`
>  Any currently logged-in users will need to log out and log back in to see the new hostname reflected.

# Configure Static IP

> Different distos have different systems for managing and configuring internet connections

[Jump to CentOS](#centos)<br>
[Jump to Ubuntu](#ubuntu)

## CentOS

0. Run `$ ip link show`, and note the interface you are going to change. (In my case, it's **ens192**).

1. Edit the file `/etc/sysconfig/network-scripts/ifcfg-<interface name>` to edit or add the following values (replacing `<PLACEHOLDERS>` as needed):

```bash
BOOTPROTO=none
ONBOOT=yes
IPADDR=<IP_ADDRESS>
PREFIX=<PREFIX>
GATEWAY=<DEFAULT_GATEWAY>
DNS1=<DNS_IP_ADDRESS_0>
```
Additionally, to specify a Search Domain, add the line `DOMAIN=<SEARCH_DOMAIN_0>`

As a more concrete example, if you were setting up a static IP of 192.168.1.140 on the network 192.168.1.128/25, with a default gateway of 192.168.1.129, and Cloudflare's `1.1.1.1` DNS server, and the search domain `example.local`, you would want to use the following values:
```bash
BOOTPROTO=none
ONBOOT=yes
IPADDR=192.168.1.140
PREFIX=25
GATEWAY=192.168.1.129
DNS1=1.1.1.1
DOMAIN=example.local
```
2. Restart the network service with `# systemctl restart network`.


## Ubuntu
> Starting with Ubuntu 18.04, networking can be configured with either **NetworkManager** or **netplan**, which will automatically configure networking based on the contents of a YAML file using either **NetworkManager** or **Systemd-networkd**.

### Using [Netplan](https://netplan.io)

0. escalate to root: `$ sudo -i`

1. get a list of network interfaces: `# ip link show`

   * from this point on, I'll be using the interface **enp3s0** for ethernet and **wlp2s0** for wi-fi. If working with a different interface, replace any reference to either of them with the appropriate interface.

2. create a new YAML file in */etc/netplan/*.
   * For the sake of these notes, I'm naming mine **02-static-ensp3s0.yaml**, but any file ending in **.yaml** should work. It's best to start with a number, so that it's clear which are prioritised (**02-static-ensp3s0.yaml** would override any contradictory settings in an existing file called **01-old-configuration.yaml**)

3. using a text editor (e.g. `vim`, `nano`, or `gedit`), add the following to the YAML file you created, replacing `<PLACEHOLDERS>` with the appropriate values:

###### FOR ETHERNET CONNECTIONS:

```YAML
network:
    version: 2
    renderer: <RENDERER>
    ethernets:
        enp3s0:
            dhcp4: no
            dhcp6: no
            addresses:
                - <IP_ADDRESS>/<PREFIX>
            gateway4: <DEFAULT_GATEWAY>
            nameservers:
                search: [<SEARCH_DOMAIN_0>]
                addresses: [<DNS_IP_ADDRESS_0>]

```

###### FOR WIFI NETWORKS:

```YAML
network:
    version: 2
    renderer: <RENDERER>
    wifis:
        wlp2s0:
            dhcp4: no
            dhcp6: no
            addresses:
                - <IP_ADDRESS>/<PREFIX>
            gateway4: <DEFAULT_GATEWAY>
            nameservers:
                search: [<SEARCH_DOMAIN_0>]
                addresses: [<DNS_IP_ADDRESS_0>]
            access-points:
                "<SSID>":
                    password: <WPA2_PASSWORD>

```
   > * *If you want/need to, you can put multiple items into the square brackets, seperated with commas.*
   > * *If you want/need to use DHCP, change the values of `dhcp4` and `dhcp6` to `yes`, and remove the `addresses`, `gateway`, and (optionally) `nameservers` sections.*
   > * `<RENDERER>` can be either `networkd` or `NetworkManager`, depeding on which you use. (**NetworkManager** is the default on Ubuntu Desktop, and **systemd-networkd** is the default for Ubuntu Server).
4. test the configuration file with `# netplan try` - this will attempt to use your settings, and revert to a previous configuration if they don't work.

5. apply the netplan configuration: `# netplan apply`

6. restart the network

   * if using **NetworkManager**: `# systemctl restart network-manager`
   * if using **systemd-network**: `# systemctl restart systemd-networkd`

### Using nmcli
> this assumes that netplan is set up to delegate control to **NetworkManager**, which is the default on Ubuntu Desktop, but not Ubuntu Server. If on Ubuntu Server, I'd reccomend sticking with **netplan/systemd-networkd**

0. escalate to root: `$ sudo -i`

1. get a list of connections with `# nmcli con show`
   * you can run `# nmcli con show --active` to only display active connections

2. edit the active connection with the following command (replacing `<PLACEHOLDERS>` as needed)

```BASH
nmcli con mod <CONNECTION> \ 
    ipv4.addresses "<IP_ADDRESS>/<PREFIX>" \
    ipv4.gateway "<DEFAULT_GATEWAY>" \
    ipv4.dns "<DNS_IP_ADDRESS_0,DNS_IP_ADDRESS_1...>" \
    ipv4.dns-search "<SEARCH_DOMAIN_0,SEARCH_DOMAIN_1...>" \
    ipv4.method "manual"
```
