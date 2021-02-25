# Amazon EC2: Access Machines Remotely

> NOTE: This covers the following two types of EC2 instances: **Red Hat Enterprise Linux** and **Windows Server 2019 with Containers**. I can't promise it will work on any other instance types.

## Accessing a RHEL Instance via SSH

This one is simple, assuming that you have the identity file saved to your hard drive.

#### Terminal Emulator on Linux/MacOS:

Run `$ ssh <username>@<ec2host> -i <path/to/identityfile.pem>`

#### PowerShell on Windows 10

Run `> ssh <username>@<ec2host> -i 'C:\<path\to\identityfile.pem>'`

##### Example:
Linux: `$ ssh eliminmax@203.0.113.203 -i ~/.aws/SYS265-SP21TRAD-EM.pem`

Windows: `> ssh eliminmax@203.0.113.203 -i 'C:\Users\Eli Minkoff\.aws\SYS265-SP21TRAD-EM.pem'`

> Note: The default username is ec2-user, but I [renamed the account to eliminmax](https://github.com/eliminmax/cncs_journal/wiki/Change-Account-Username-(Linux)). My identity file is stored on my primary system (A Laptop running Ubuntu Budgie 20.04) at *~/.aws/SYS265-SP21TRAD-EM.pem*, so for me, to access my RHEL instance at 203.0.113.203[\*](#Disclaimer), I would run the following:


##### Adding EC2 devices to SSH config

**Method 1 (not recommended, Linux only):**

 To avoid needing to specify the identity file every time, assuming that you only use one identity file, you can use my hacked-together script found [here](https://github.com/eliminmax/cl-net-utils/blob/main/ec2-ssh-config.sh).
<details>
<summary><em>Why use this script?</em></summary>
There are a few intersecting problems at play that prevent this from being a straightforward process: Amazon EC2 instances do not have static IP addresses, and every time they stop and start again, they have a new IP address any of several hundred different IP ranges, so adding a Host to your SSH config doesn't work. OpenSSH does not play nice with CIDR notation in its config files, so I adapted <a href="https://serverfault.com/a/1043429">this techinque for using Match in SSH config files</a> to use a list of addresses. Getting the list requires parsing a JSON file provided by Amazon, filtering out the non-EC2 IP ranges, and removing any excess data, and saving the result to a file. The script just does that automatically, rather than making you deal with it yourself.
</details>

0. Install `jq` and `grepcidr`

    > on Debian/Ubuntu systems, run `# apt install jq grepcidr -y`

1. Download the script: `$ wget https://raw.githubusercontent.com/eliminmax/cl-net-utils/main/ec2-ssh-config.sh`

2. Mark it as executable with `$ chmod u+x ec2-ssh-config.ssh`

3. Run the script with `$ ./ec2-ssh-config.ssh`, and enter the path to the identity file.

**Method 2 (recommended):**

0. [Set up Dynamic DNS with YDNS.io](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Dynamic-DNS-with-YDNS.io)

1. Edit or create user-specific ssh config (**~/.ssh/config** on Linux, and **%userprofile%\.ss.\config** on Windows), adding the following:

```
Host name.ydns.eu
	IdentityFile path/to/identityfile
```

## Accessing a Windows Server instance with RDP

Ensure that the EC2 firewall is configured to allow Inbound RDP traffic. ([Amazon EC2: Firewall Management](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Firewall-Management))

#### On Windows:

Use Remote Desktop Connection. Enter the IP address, and when it asks for your credentials, enter them. ([How to find the default password for your instance](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Get-Default-Windows-Password))

#### On Linux:
I'd recommend [Remmina](https://remmina.org/), with the Remmina RDP plugin. From the **Remmina Remote Desktop Client Window**, choose **RDP** in the drop-down, and enter the IP address. Enter the credentials when prompted. ([How to find the default password for your instance](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Get-Default-Windows-Password))



###### Disclaimer
> Note: for the sake of security and clarity, I replaced the actual IP addresses of the EC2 instances with fake ones, chosen from the Documentation Address Blocks defined in [RFC 5737](https://tools.ietf.org/html/rfc5737). The actual addresses are different, and changed throughout, because EC2 instances get a new public IP address every time they start up.
