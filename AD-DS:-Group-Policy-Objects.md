> This is made for Windows Server 2019 Standard Edition version 1809, and I can not guarantee it works on any other version of Windows Server.

# Creating and Configuring Group Policy Objects

0. Starting within **Server Manager**, switch to the **AD DS** tab, and right click the server. Click **`Tools`** on the menu bar, and select **`Group Policy Management`** from the drop-down.

###### (If the GPO you want to edit already exists, and you don't want to change membership or permissions, skip to step 4).

1. To add a new GPO, right click the desired location, and click **`Create a GPO in this domain, and Link it here...`**. (The actual location will be in `Domains\<domain>\Group Policy Objects\`, but this will add a link in the desired location).

2. Under the `Scope` tab, add any groups, users, and/or computers that the GPO should apply to.

3. ***This step is only needed if you want to change permissions to view or edit this GPO.*** Under the `Delegation` tab, click **`Advanced...`**, and set the permissions.

4. Along the sidebar, right click the GPO you want to edit, and select **`Edit...`**. Configure the policies as desired.

**IMPORTANT:** Changes to User Configuration take effect at login, so any group members who are currently logged in will not see any effects until they log out and log back in. Computer Configuration changes take effect at boot, so any computers in the group will need to be rebooted before any changes take effect.
