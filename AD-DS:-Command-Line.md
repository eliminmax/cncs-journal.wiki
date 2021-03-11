# AD DS via Command Line

> <details>
> <summary>Meaning of different command prompts</summary>
> Unix/Linux: <code>$</code>: can be run as normal user<br>
> Unix/Linux: <code>#</code>: must be run as root (or with <code>sudo</code>)<br>
> Windows: <code>></code>: Command Prompt or PowerShell<br>
> Windows: <code>PS></code>: PowerShell only<br>
> Unix/Linux and Windows: <code>$/></code>,<code>#/></code>: Works in Windows and Unix/Linux. On Windows, you might need to put file paths in quotes.
> </details>

This document includes instructions for managing parts of Active Directory Domain Services through the command line. If you are in a gui-free environment, you can invoke **PowerShell** with `> powershell`, and return to the normal command prompt with `PS>exit`

## Install and Configure Active Directory Domain Controller Software

To install and configure the Active Directory Domain Controller software, do the following:

0. Configure the hostname and network using `> sconfig`

1. run `PS> Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

### Set up AD DS Forest

To set up a new AD DS Forest, run `PS> Install-ADDSForest -DomainName <yourdomain>`

> (e.g. to set up the forest for the domain example.com, you would run `PS> Install-ADDSForest -DomainName example.com`

### Print DNS Records

To print all DNS type A records stored on the AD DNS Server, run `PS> Get-DnsServerResourceRecord -ZoneName <AD DS DNS Zone> -ComputerName <AD DS DNS Server> -RRType A`

> e.g. for a domain in the network example.com, with a DNS server at dns01.example.com, it would be `PS> Get-DnsServerResourceRecord -ZoneName example.com -ComputerName dns01 -RRType A`

For reverse lookup zones, you can run the same command, but instead of `-RRType A`, you'd need to specify `-RRType Ptr`, and `-ZoneName` would need to be the reverse lookup zone.

> e.g. for the same domain as before, if the network was at 192.0.2.0/24, the command would be `PS> Get-DnsServerResourceRecord -ZoneName 2.0.192.in-addr.arpa -ComputerName dns01 -RRType PTR`
