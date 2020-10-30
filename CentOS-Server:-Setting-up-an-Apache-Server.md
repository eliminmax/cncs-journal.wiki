# Setting up an Apache Server on CentOS

To set up Apache, follow these simple steps (must be done as root or with sudo):

0. Install the Apache software by running the following command, and confirm installation: `yum install httpd`

1. Start the httpd service, and set it to run at boot: `systemctl start httpd ; systemctl enable httpd`

0. Allow the http and https services through the firewall: `firewall-cmd --add-service=http --permanent ; firewall-cmd --add-service=https --permanent`