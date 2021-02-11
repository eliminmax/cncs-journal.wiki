# Enable Remote Management
To enable remote management on a Windows Server, run
```Powershell
Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
```