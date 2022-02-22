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

> (e.g. to set up the forest for the domain for.example, you would run `PS> Install-ADDSForest -DomainName for.example`

### Add DNS Records

0. Set up a Reverse Lookup zone

To add a DNS Reverse Lookup zone for 192.0.2.0/24, run `PS> Add-DnsServerPrimaryZone -NetworkID "192.0.2.0/24" -ReplicationScope "Domain"`

1. Add A record w/ associated PTR record: `PS> Add-DnsServerResourceRecordA -Name "host" -ZoneName "for.example" -IPv4Address "192.0.2.201" -CreatePtr

### Print DNS Records

To print all DNS type A records stored on the AD DNS Server, run `PS> Get-DnsServerResourceRecord -ZoneName <AD DS DNS Zone> -ComputerName <AD DS DNS Server> -RRType A`

> e.g. for a domain in the network for.example, with a DNS server at dns01.for.example, it would be `PS> Get-DnsServerResourceRecord -ZoneName for.example -ComputerName dns01 -RRType A`

For reverse lookup zones, you can run the same command, but instead of `-RRType A`, you'd need to specify `-RRType Ptr`, and `-ZoneName` would need to be the reverse lookup zone.

> e.g. for the same domain as before, if the network was at 192.0.2.0/24, the command would be `PS> Get-DnsServerResourceRecord -ZoneName 2.0.192.in-addr.arpa -ComputerName dns01 -RRType PTR`

## Organizational Units

### Create an Organizational Unit

Use the `New-ADOrganizationalUnit` cmdlet: `PS> New-ADOrganizationalUnit -Name "Example OU" -Path "DC=for,DC=example"`

   * Read more at the [PowerShell Docs](https://docs.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit?view=windowsserver2019-ps)

### Delete an Organizational Unit

Use the `Remove-ADOrganizationalUnit` cmdlet: `PS> Remove-ADOrganizationalUnit -Identity "OU=Example OU,DC=for,DC=example"`

   * Read more at the [PowerShell Docs](https://docs.microsoft.com/en-us/powershell/module/activedirectory/remove-adorganizationalunit?view=windowsserver2019-ps)

### Move an Object into an Organizational Unit

Use the `Move-ADObject` cmdlet: `PS> Move-ADObject -Identity "CN=Example User,CN=Users,DC=for,DC=example"`

   * Read more at the [PowerShell Docs](https://docs.microsoft.com/en-us/powershell/module/activedirectory/move-adobject?view=windowsserver2019-ps)

## Parsing Event Logs

Use the `Get-WinEvent` command

  * Read more at the [PowerShell Docs](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-7.1)
