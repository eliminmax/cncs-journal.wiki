# SYS/NET/SEC-480-01: Advanced DevOps

<!-- vim-markdown-toc GFM -->

* [Milestone 1](#milestone-1)
  * [Notes](#notes)
  * [Device Configuration](#device-configuration)
  * [New Pages](#new-pages)
* [Milestone 2](#milestone-2)
  * [New Pages](#new-pages-1)
* [Milestone 3](#milestone-3)

<!-- vim-markdown-toc -->

## Milestone 1

### Notes

An unfortunate accident led to me losing my working notes partway through the process of working on this project.

### Device Configuration

Rather than Xubuntu, I installed Debian with the XFCE environment. I then modified my user's .bashrc file (see diff [here](/eliminmax/cncs-journal/blob/master/480/Milestone1/bashrc.diff)), and appended some customisation to the system `/etc/bash.bashrc` file - the additions can be seen ([here](/eliminmax/cncs-journal/blob/master/480/Milestone1/system.bashrc.additions)). A list of manually-installed packages can be found ([here](https://github.com/eliminmax/cncs-journal/blob/master/480/Milestone1/apt_manual_installed)), and the commands used to configure the VyOS Router, with some information redacted, can be found [here](/eliminmax/cncs-journal/blob/master/480/Milestone1/vyos_configuration).

### New Pages

* [IPMI: Install An OS](./IPMI%3a-Install-An-OS.md)
* [ESXi: Installation](./ESXi%3a-Installation.md)
* [ESXi: WebUI](./ESXi%3a-WebUI.md)

## Milestone 2

### New Pages

* [Powershell: Active Directory Administration](./Powershell%3a-Active-Directory-Administration) (Sort of - I took an older page, migrated it to the new location, heavily adjusted its formatting, and added the sections about DHCP and user creation.

## Milestone 3

This was a pain - I thought I'd be clever and set this up while waiting for windows updates for the domain controller, but alas, that did not play out how I'd hoped. It failed several times, even after the server was set up, in different ways every time, because of the lack of a PTR record for its domain name, or because it detected the previous failed installs even though I'd deleted them. At one point, while waiting on the 4th or 5th attempt, I got bored, and logged into ESXi from within the debian-xfce-wan management system, and opened the browser console of the very same debian-xfce-wan management system. It was not nearly as interesting a result as I'd hoped. I then documented what I'd done on this page.
