> This is made for Windows Server 2019 Standard Edition version 1809, and I can not guarantee it works on any other version of Windows Server.

## Setting Up Active Directory Domain Services on a custom local domain

0. Within the Windows Server OS, open **Server Manager**, and switch to the **Local Server** tab on the sidebar.

1. Within the ***Manage*** menu, click **`Add Roles And Features`**.

2. Select the **Role-based or feature-based installation**, then choose the **Active Directory Domain Services** option.

3. When the installation completes, open the notification (![screenshot of notification menu button](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys255/lab_2/windows_server_19_server_manager_4.png)) menu, and click **`Promote this server to a domain controller`**.

4. Select `Add a new forest`, and enter the domain name *(in my case, it's `eli.local`)*.

5. Set a DSRM password _(it would be stupid for me to write mine out on a public GitHub wiki, so I won't)_. Finish configuration and reboot.


***

## Add a local device to the network

0. Within **Server Manager**, switch to the **DNS** tab, right click the server, and click **`DNS Manager`**.

1. Expand the sidebar objects until you find the `Forward Lookup Zones` directory, and right click your domain within it. Click **`New Host (A or AAAA)...`**.

2. Type in the hostname and IP in the proper fields *(in my case, those would be `fw01-eli` and `10.0.5.2` respectively)*, and check `Create associated pointer (PTR) record`. Ignore the "DNS" Warning.

3. Right click the `Reverse Lookup Zones` directory and select **`New Zone...`**, and configure it with the Network ID *(In my case, it's `10.0.5. `)*.

4. Open the configuration for your Forward Lookup Zone host from steps 1-2, uncheck `Updated associated pointer (PTR) record`, click `Apply`, then check it again, then click `OK`.

5. On the device you want to add, change the DNS Server to the IP address of the server you've been working on.

###### Note: everything beyond this point assumes that you have at least one domain admin on the network. If you don't, before you continue, follow the instructions below to add a user, and add it to the group "Domain Admins"
6. On the device you want to add, open **Control Panel**, and navigate to `Control Panel\System and Security\System`, and open System Properties. 

7. Click the **`Change..`** button, and within the `Member of` box, select `domain`, and enter the name of the domain. Enter a Domain Admin's username and password, then reboot.

## Add users to the network

0. Starting within **Server Manager**, switch to the **AD DS** tab, and right click the server. Click **`Active Directory Users and Computers`**.

1. Find the desired location, right click it, and select **`New > User`**. Enter the user information.

2. ***If you want the user to be a part of a group***, right click the User object, select **`Add to a group...`**, and add the group's name to the *Object Names* List

## Add other objects to the network

0. Starting within **Server Manager**, switch to the **AD DS** tab, and right click the server. Click **`Active Directory Users and Computers`**.

1. Find the desired location, right click it, and select **`New > <desired object type>`**. Enter the object name, and select the desired settings.