# Adding a CentOS server to an AD DS network

> <details>
> <summary>Meaning of different command prompts</summary>
> Unix/Linux: <code>$</code>: can be run as normal user<br>
> Unix/Linux: <code>#</code>: must be run as root (or with <code>sudo</code>)<br>
> Windows: <code>></code>: Command Prompt or PowerShell<br>
> Windows: <code>PS></code>: PowerShell only<br>
> Unix/Linux and Windows: <code>$/></code>,<code>#/></code>: Works in Windows and Unix/Linux. On Windows, you might need to put file paths in quotes.
> </details>

To add a CentOS server to an AD DS network, do the following:

0. Run the following command to install the required software:
`# yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

1. Join the domain with the following command `realm join --user=<a_domain_admin>@<domain> <domain>` (You will need to enter the domain admin's password

2. It's that simple. You can now log on to the CentOS server with AD DS accounts, and the server should now show up under the **Computers** directory in Active Directory Users and Computers
