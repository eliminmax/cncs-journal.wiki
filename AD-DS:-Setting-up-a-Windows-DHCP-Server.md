To set up a DHCP server on Windows using AD DS, do the following:

0. In Server Manager, add the **DHCP** role to the server you intend to use for DHCP, and add **DHCP Server Tools** feature (found In Remote Server Administration Tools > Role Administration Tools) to the Domain Controller

1. A DHCP tab will appear on the sidebar of Server Manager. Switch over to it.

2. There will be a notice that reads "⚠️ Configuration required for DHCP Server at <hostname>". Click "More..."

5. Click "Complete DHCP configuration" in All Servers Task Details and Notifications, and authorize a user to manage it.

42. In Server Manager, Go to the tools Menu, and open the DHCP configuration window

64. In the Action menu, go to `Manage Authorized Servers` and add the DHCP Server to the console.

999999999. Right Click `<DHCP server> > IPv4`and add a scope, and configure the range of IP addresses it's able to offer, and the network settings (Default Gateway, Domain, and DNS). Save the configuration and deploy your DHCP.

###### Source: [Install and Configure DHCP Server on Windows Server 2019 | ComputingForGeeks](https://computingforgeeks.com/how-to-install-and-configure-dhcp-server-on-windows-server/)