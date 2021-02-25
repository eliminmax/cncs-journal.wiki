# Setting up Dynamic DNS with YDNS.io

> Dynamic DNS (a.k.a. DDNS) services automatically update DNS records whenever a device's public IP changes, so that there is a consistent way to access a device which might not have a persistent public IP. There are various DDNS providers out there, both free and paid. When setting up DDNS on my RHEL EC2 instance, I found the free DDNS provider YDNS.io to be quite easy to use.

## Setup

0. Create an account on [YDNS.io](https://ydns.io)

1. Launch the EC2 instance you want to configure

2. On your YDNS account home, click the **`+ New Host`** button, choose a domain from the dropdown menu, and enter a name, then enter the EC2 instance public IP Address in the content field.


## For Linux EC2 instances:

3. Escalate to root with `$ sudo -i`

4. Install cURL, if necessary, then run the following: `# curl -o /root/ddns-updater.sh https://raw.githubusercontent.com/ydns/bash-updater/master/updater.sh`

5. Set the permissions to 700 for **ddns-updater.sh**: `# chmod 700 ddns-updater.sh`

6. Edit **# ddns-updater.sh**, so that the values of `$YDNS_USER` and `$YDNS_PASSWD` reflect either your login or [api](https://ydns.io/user/api) credentials, and the change the `$YDNS_HOST` value to reflect the name and domain you chose in Step 2.

7. Edit your crontab with `# crontab -e`, and add the line `@reboot /root/ddns-updater.sh &>/dev/null`


## For Windows EC2 instances:

3. Download and install [DDNS Updater](https://ddnsupdater.videocoding.org/download.html).

4. In the configuration window, enter your credentials, and set the IPv4 Update URL to "**h<span>ttps://ydns.io/api/v1/update/?host=exa</span>mple.ydns.eu**" (replacing "**example.ydns.eu**" with the name and domain you chose in step 2).

5. (Optional) Set the External check URL to "**h<span>ttps://ydns.io/api/v1/i</span>p**".

Note: I've noticed when testing this that it takes a minute or two after starting a Windows instance for DDNS Updater to work its magic.
