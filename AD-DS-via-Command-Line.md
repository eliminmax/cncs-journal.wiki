> This document includes instructions for managing parts of Active Directory Domain Services through the command line. If you are in cmd, you can invoke PowerShell by running **`powershell`**, and return to cmd with **`exit`**.

### Install and Configure Active Directory Domain Controller Software
To install and configure the Active Directory Domain Controller software, do the following:

0. Configure the hostname and network using **`sconfig`**.

1. Invoke powershell and run **`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`**

### Set up AD DS Forest
To set up a new AD DS Forest, run **`Install-ADDSForest -DomainName <your.domain>.`**
> (e.g. to set up the forest for the domain eli.local, you would run **`Install-ADDSForest -DomainName eli.local`**
