# VMware PowerCLI

<!-- vim-markdown-toc GFM -->

* [Overview](#overview)
  * [Connect to Server](#connect-to-server)

<!-- vim-markdown-toc -->

## Overview

PowerCLI is a PowerShell module used to manage VMware ESXi and VCenter servers. To start, [install it](./PowerShell%3a-Useful-Snippets#install-module), then run the following to configure it:

```powershell
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -ParticipateInCeip $False 
```

This will ignore invalid certificates, which VMware servers have out-of-the-box, and disable the "Customer Experience Improvement Program" telemetry.

### Connect to Server

```powershell
$powercli_creds = Get-Credentials
Connect-VIServer -Server 'esxi.for.example' -Protocol 'https' -Credential $powercli_creds
```
