> This document includes instructions for managing parts of Active Directory Domain Services through the command line. If you are in cmd, you can invoke PowerShell by running **`powershell`**, and return to cmd with **`exit`**.

### Install and Configure Active Directory Domain Controller Software
To install and configure the Active Directory Domain Controller software, do the following:

0. Configure the hostname and network using **`sconfig`**.

1. Invoke powershell and run **`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`**

### Set up AD DS Forest
To set up a new AD DS Forest, run **`Install-ADDSForest -DomainName <your.domain>.`**
> (e.g. to set up the forest for the domain eli.local, you would run **`Install-ADDSForest -DomainName eli.local`**

### Print DNS Records
To print DNS type A records stored on the AD DNS Server, run **`Get-DnsServerResourceRecord -ZoneName <AD DS DNS Zone> -ComputerName <AD DS DNS Server> -RRType A`**
> e.g. for a domain in the network example.lan, with a DNS server at dns01.example.lan, it would be **`Get-DnsServerResourceRecord -ZoneName example.lan -ComputerName dns01 -RRType A`**

For reverse lookup zones, you can run the same command, but instead of **`-RRType A`**, you'd need to specify **`-RRType Ptr`**, and -ZoneName would need to be the reverse lookup zone.
> e.g. for the same domain as before, if the network was at 10.0.0.0/24, the command would be **`Get-DnsServerResourceRecord -ZoneName 0.0.10.in-addr.arpa -ComputerName dns01 -RRType PTR`**