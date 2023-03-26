# Wireguard VPN Setup and Configuration

Wireguard is a VPN protocol that was originally made for Linux, and it has support built into the Linux kernel.

## Wireguard connection from Windows to VyOS

For this example, we'll allow connections from a Windows 10 device called `remote` to a VyOS device `fw`, to access the `10.10.20.0/24` network (I am *killing it* in terms of creative names tonight)

<details>
<summary><em><strong>Disclaimer about the use of keys here</strong></em></summary>
<em>You should NEVER, and I mean <strong>NEVER,</strong> share any sort of private key - the key pairs I am using here was generated exclusively to be used on this page, and is not, and will never be, used in any sort of real-world environment, even a virtualized one. I spun up a generic Debian Docker container, installed <code>wireguard-tools</code>, generated the two example key pairs, then deleted the container.</em>
</details>

### On `remote`:

0. Download and install Wireguard from [the official link](https://www.wireguard.com/install/), and create a new tunnel.
1. Save the public key (for this example, let's say it's `cYPncKxxCovLYXrvdFoUJL/y2AK7FUOOfYkQE8O+bm0=`)

### On `fw`:

0. **Config mode:** run the following
```
set interfaces wireguard wg0 address '10.10.10.1/24'
set interfaces wireguard wg0 peer ctrl allowed-ips '10.10.10.10/32'
set interfaces wireguard wg0 peer ctrl public-key 'cYPncKxxCovLYXrvdFoUJL/y2AK7FUOOfYkQE8O+bm0='
set interfaces wireguard wg0 port '54321'
run generate pki wireguard key-pair install interface wg0
```
1. Save the public key (for this example, let's say it's `bHit6VZXq8D+xwgaFMQiWGWqNDXPLnZRdqfwV1H44Ro=`)

### Back to `remote`:
Edit the tunnel, so that it reads similarly to the one below

```ini
[Interface]
PrivateKey = kNuGO3KZeqXKj0SgQEdGNVDVqCjeIwE1hazaBVcni1k=
Address = 10.10.10.10/32

[Peer]
PublicKey = bHit6VZXq8D+xwgaFMQiWGWqNDXPLnZRdqfwV1H44Ro=
AllowedIPs = 10.10.10.1/32, 10.10.20.0/24
Endpoint = 10.10.10.1:54321
```
2. Click the button to activate the tunnel - it should be ready to go now
