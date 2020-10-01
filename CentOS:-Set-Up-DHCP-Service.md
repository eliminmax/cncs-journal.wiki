## Set Up DHCP Service
To set up the DHCP service on CentOS, do the following as root (or with sudo):

0. Install dhcp with the following command: `yum install dhcp`.

1. Edit the dhcp config file (**/etc/dhcp/dhcpd.conf**). Add the following, filling in the blanks. Anything in [square brackets] is optional:

```
subnet ___.___.___.___ netmask ___.___.___.___ {
    option routers ___.___.___.___;
    option subnet-mask ___.___.___.___;
    [option domain-name ________.___;]
    option domain-name-servers ___.___.___.___[, ___.___.___.___];
    range ___.___.___.___ ___.___.___.___;
}
```

**Example**: if you had a network `192.168.0.0/22`, with a router at `192.168.0.1`, and the domain `domain.local`, and you wanted to reserve addresses 192.168.0.1 through 192.168.1.127 for static IP addresses, and you were using Cloudflare's `1.1.1.1` DNS server, you'd want the following configuration:

```
subnet 192.168.0.0 netmask 255.255.252.0 {
    option routers 192.168.0.1;
    option subnet-mask 255.255.252.0;
    option domain-name domain.local;
    option domain-name-servers 1.1.1.1, 1.0.0.1;
    range 192.168.1.128 192.168.3.254;
}
```
2. Start the service by running the command `systemctl start dhcpd`, and set it to start at boot with `systemctl enable dhcpd`.

3. Allow the DHCP service through the firewall with the command `firewall-cmd --add-service=dhcp --permanent`, then reload the firewall with `firewall-cmd --reload`.
