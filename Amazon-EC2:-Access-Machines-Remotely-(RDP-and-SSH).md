# Amazon EC2: Access Machines Remotely

> NOTE: This covers the following two types of EC2 instances: **Red Hat Enterprise Linux** and **Windows Server 2019 with Containers**. I can't promise it will work on any other instance types.

## Accessing a RHEL Instance via SSH
This one is simple, assuming that you have the identity file saved to your hard drive.

#### Using a terminal emulator:

Run `ssh <username>@<ec2host> -i <path/to/identityfile.pem>`

The default username is ec2-user, but I [renamed the account to eliminmax](https://github.com/eliminmax/cncs_journal/wiki/Change-Account-Username-(Linux)). My identity file is stored on my primary system (An Ubuntu Budgie 20.04 Laptop) at *~/.aws/SYS265-SP21TRAD-EM.pem*, so for me, to access my RHEL instance at 203.0.113.203[\*](#Disclaimer), I would run the following:

```bash
ssh eliminmax@203.0.113.203 -i ~/.aws/SYS265-SP21TRAD-EM.pem
```

###### Disclaimer
> Note: for the sake of security, I replaced the actual IP addresses of the EC2 instances with fake ones, chosen from the Documentation Address Blocks defined in [RFC 5737](https://tools.ietf.org/html/rfc5737). The actual addresses are different, so dont try to access them!
