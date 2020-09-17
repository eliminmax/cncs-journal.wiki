## Setting Up Active Directory Domain Services on a custom local domain
*(On MS Windows Server 2019)*

0. Within the Windows Server OS, open **Server Manager**, and switch to the **Local Server** tab on the sidebar

1. Within the ***Manage*** menu, click `Add Roles And Features`

2. Select the **Role-based or feature-based installation**, then choose the **Active Directory Domain Services** option.

3. When the installation completes, open the notification (![screenshot of notification menu button](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys255/lab_2/windows_server_19_server_manager_4.png)) menu, and click `Promote this server to a domain controller`.

4. Select `Add a new forest`, and enter the domain name _(in my case, it's `eli.local`)_

5. Set a DSRM password _(it would be stupid for me to write mine out on a public GitHub wiki, so I won't)_. Finish configuration and reboot.


***

## Add a local device

0. Within **Server Manager**, switch to the **DNS** Tab, right click the server, and click **DNS Manager**

1. Expand the sidebar objects until you find the `Forward Lookup Zones` directory, and right click your domain within it. Click **New Host (A or AAAA)...**

2. Type in the hostname and IP in the proper fields, and check `Create associated pointer (PTR) record`. Ignore the "DNS" Warning.

3. Right click `Reverse Lookup Zones` and select **New Zone..."