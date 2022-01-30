# Linux: VyOS Router and Firewall

## Configuration

*Much like [Cisco routers and switches](Cisco-Router-Switch-Commands), VyOS has a specific configuration mode, accessible with the `configure` command.*

### Entering Configuration Mode

Run the `configure` command

### Save Configuration Changes

In configuration mode, run `commit`, then run `save`.

To leave configuration mode, run `exit`.

### Basic system configuration

***Unless otherwise specified, run all of these in Configuration mode.***

#### Set hostname:

`set system host-name <hostname>`

### Change password for user

`set system login user <username> authentication plaintext-password <password>`

* [the VyOS docs](https://docs.vyos.io/en/latest/configuration/system/login.html#local) explicitly state that passwords entered this way "will be automatically transferred into a secure hashed password and not saved anywhere in plaintext."
* if you'd rather not enter a visible plaintext password at all (and who could blame you), and have a hashed password available, you could replace the `plaintext-password <password>` part of the command with `encrypted-password <hashed-password>`

### Configure SSH to use Key-based Authentication

#### The VyOS way

(from the [VyOS Docs](https://docs.vyos.io/en/latest/configuration/system/login.html#ssh-key-based-authentication))

`set system login user <username> authentication public-keys <identifier> key <key>`

#### The way I did it

(on SSH client)

`ssh-copy-id <username>@<address>`

### Remote Syslog

([from the VyOS Docs](https://docs.vyos.io/en/latest/configuration/system/syslog.html#cfgcmd-set-system-syslog-host-address-facility-keyword-level-keyword))

`set system syslog host <address> facility <keyword> level <keyword>`

For a list of keywords to use, see [The VyOS Docs](https://docs.vyos.io/en/latest/configuration/system/syslog.html#facilities)

### Configure Routing

> VyOS does its own thing that's different enough from other Linux systems to justify a section in the general [Linux: Setup: Hostname and Static IP](Linux%3a-Setup%3a-Hostname-and-Static-IP) page. 
> ~~(I am not only writing this because I am supposed to have a single dedicated VyOS page on this wiki.)~~
**For this example, I am using the interface eth0 connected to WAN, with the static IP address 203.0.113.5/24, and the default gateway 203.0.113.1, and Cloudflare's 1.1.1.1 DNS servers; and the interface eth1 connected to LAN, with the static IP address 10.10.40.1/24**

***YOU MUST `commit` AND `save` FOR CHANGES TO TAKE EFFECT***

0. Disable DHCP on interface (if necessary)
```
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
```

1. Set interface descriptions
```
set interfaces ethernet eth0 description WAN-IF
set interfaces ethernet eth1 description LAN-IF
```

2. Set up IP addresses
```
set interfaces ethernet eth0 address 203.0.113.5/24
set interfaces ethernet eth1 address 10.10.40.1/24
```

3. Set up default route and name server
```
set protocols static route 0.0.0.0/0 next-hop 203.0.113.1
set system name-server 1.1.1.1
```

4. NAT forwarding
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 outbount-interface eth0
set nat source rule 10 source address 10.10.40.0/24
set nat source rule 10 translation address masquerade
```

5. DNS forwarding
```
set service dns forwarding listen-address 10.10.40.1
set service dns forwarding allow-from 10.10.40.0/24
set service dns forwarding system
```
