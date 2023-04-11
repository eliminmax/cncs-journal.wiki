# VMware PowerCLI

<!-- vim-markdown-toc GFM -->

* [Overview](#overview)
  * [Connect to Server](#connect-to-server)
  * [List VMs](#list-vms)
  * [Start/Stop VMs](#startstop-vms)
  * [Create Snapshot](#create-snapshot)
  * [Create Linked Clone From Snapshot](#create-linked-clone-from-snapshot)
  * [Create a Virtual Network](#create-a-virtual-network)

<!-- vim-markdown-toc -->

## Overview

PowerCLI is a Powershell module used to manage VMware ESXi and VCenter servers. To start, [install it](./Powershell%3A-Useful-Snippets#install-module), then run the following to configure it:

```powershell
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -ParticipateInCeip $False
```

This will ignore invalid certificates, which VMware servers have out-of-the-box, and disable the "Customer Experience Improvement Program" telemetry.

Note that there's a variety of ways to reference VMs, and I switch between them throughout this document, to help illustrate them. In general, it's a good idea to stick to a specific style.

### Connect to Server

```powershell
$powercli_creds = Get-Credentials
Connect-VIServer -Server 'esxi.for.example' -Protocol 'https' -Credential $powercli_creds
```

### List VMs

Once connected to a server, you can run `Get-VM` to get a list of VMs, optionally restricting them to specific criteria, like location (`-Location`), or tags (`-Tag`), etc.

### Start/Stop VMs

The `Start-VM` and `Stop-VM` cmdlet are used for this purpose:

```powershell
$foo = Get-VM -Name foo
Start-VM -VM $foo
Stop-VM -VM $foo
```

### Create Snapshot

```powershell
Get-VM -Name foo | New-Snapshot -Name "Foo-Snapshot-$(Get-Date -Format FileDateTimeUniversal)"
```

### Create Linked Clone From Snapshot

```powershell
New-VM -Name LinkedToBaz -LinkedClone -ReferenceSnapshot (Get-Snapshot -Name 'To-Clone' -VM 'Baz') -VM 'Baz'
```

### Create a Virtual Network

This one has 2 steps - Create the virtual switch, and create the port group associated with it.
```powershell
$NetworkName = 'Foonet'
$vswitch = New-VirtualSwitch -Name $NetworkName -VMHost '192.0.2.127'
$vportgrp = New-VirtualPortGroup -Name $NetworkName -VirtualSwitch $vswitch
```
