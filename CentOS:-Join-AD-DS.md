# Adding a CentOS server to an AD DS network
To add a CentOS server to an AD DS network, do the following (either with sudo or as root):

0. Run the following command to install the required software:
`yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

1. Join the domain with the following command `realm join --user=<a_domain_admin>@<domain> <domain>` (You will need to enter the domain admin's password

2. It's that simple. You can now log on to the CentOS server with AD DS accounts, and the server should now show up under the **Computers** directory in Active Directory Users and Computers