## Setting Up Active Directory Domain Services on a custom local domain
*(On MS Windows Server 2019)*

0. Within the Windows Server OS, open **Server Manager**, and switch to the **Local Server** tab on the sidebar

1. Within the ***Manage*** menu, click `Add Roles And Features`

2. Select the **Active Directory Domain Services** option

3. When the installation completes, open the :triangular_flag_on_post: *(notifications)* menu option, and click `Promote this server to a domain controller`.

4. Select `Add a new forest`, and enter the domain name _(in my case, it's `eli.local`)_

5. Set a DSRM password _(it would be stupid for me to write mine out on a public Github wiki)_. Finish configuration and reboot.


***

## Add a local device

0. Within **Server Manager**, switch to the **DNS** Tab

1. 