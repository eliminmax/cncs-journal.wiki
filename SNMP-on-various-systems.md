# CentOS Server
To enable SNMP on a CentOS server, install the net-snmp-utils and net-snmp packages with yum (`sudo yum install net-snmp-utils net-snmp -y`) and edit the configuration file at **/etc/snmp/snmpd.conf** to suit your needs. (The appropriate configuration for my purposes was provided in a class lab, so I'm not in a position to get into details about this. I will add details at a later point when I am able to get more in-depth).

# Windows Server (Via AD DS)
To enable SNMP on a Windows server managed by AD DS, install the SNMP feature through Server Manager, and (if needed) install the associated Remote Administration Feature (i.e. SNMP-Tools) on the appropriate server. If needed, [enable remote management](https://github.com/eliminmax/cncs_journal/wiki/AD-DS:-Enable-Remote-Management).
> Note: To install the Remote Administration Feature locally as a Domain Admin, I had to run Server Manager as Administrator, for some reason).

# pfSense Firewall/Router
To enable SNMP on a pfSense firewall/router, go to the web admin interface, and, from the Services drop-down, select SNMP. Fill in the fields with the appropriate values, save, and click the restart service button at the top of the pag