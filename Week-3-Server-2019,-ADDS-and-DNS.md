# Windows Server 2019

## Configuring the Server using the Server Manager App:
### Setting the IP and Hostname
0. Open the **Server Manager** app. On the sidebar, click **Local Server**.

    ![Screenshot of Server Manager UI](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys255/lab_2/windows_server_19_server_manager_0.png)

1. Within the **Properties** window, click on the **Ethernet0** field.

    ![Screenshot of Ethernet Status Window with Properties Button Highligted](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys255/lab_2/windows_server_19_server_manager_1.png)

2. In the new window, double-click the Ethernet0 option, click the **Configuration** button, and scroll to the **IPv4** option.

    ![Screenshot of Ethernet Properties window with Internet Protocol Version 4 (TCP/IPv4) Highlighted](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys255/lab_2/windows_server_19_server_manager_2.png)

3. Click the **Properties** button, and enter the static IP configuration. Switch back over to the main **Server Manager**

4. Click the **Computer Name**, and, in the configuration window that comes up, click the **Change...** button.

***IMPORTANT NOTE: do not just change the Description. I overlooked this, and had to go back after rebooting, and reboot a second time.***

    ![Screenshot of the System Properties window, with the "Change..." button highlighted](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys255/lab_2/windows_server_19_server_manager_3.png)

5. Set the new hostname and reboot.