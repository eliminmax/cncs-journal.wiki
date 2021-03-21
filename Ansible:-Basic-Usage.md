# Ansible: Basic Usage

> <details>
> <summary>Meaning of different command prompts</summary>
> Unix/Linux: <code>$</code>: can be run as normal user<br>
> Unix/Linux: <code>#</code>: must be run as root (or with <code>sudo</code>)<br>
> Windows: <code>></code>: Command Prompt or PowerShell<br>
> Windows: <code>PS></code>: PowerShell only<br>
> Unix/Linux and Windows: <code>$/></code>,<code>#/></code>: Works in Windows and Unix/Linux. On Windows, you might need to put file paths in quotes.
> </details>

## Installation

Follow the instructions in [the documentation](https://docs.ansible.com/ansible/latest/installation_guide/index.html)

(optional, but highly recommended) [Set up SSH Key-based Authentication](SSH#set-up-key-based-authentication)

  * if you don't, you'll need to add `--ask-pass` and type out the SSH password every time, an 

## Basic Usage

### Set up an inventory file

At its most basic, an inventory file contains a list of hostnames, with one per line. If no inventory file is specified, **Ansible** defaults to */etc/ansible/hosts*

### Run a command on all hosts in inventory

`$ ansible all -a <COMMAND> -i <INVENTORY_FILE>`

### Run a module on all hosts in inventory

`$ ansible all -m <MODULE> -i <INVENTORY_FILE>`

### Group Headers

You can group hosts with **Group Headers**, and specifically target them by **Header**:

In *inventory.txt*:

```plaintext
[grouped-hosts]
grouped-host-0
grouped-host-1
```
Ping tagged machines:

`$ ansible grouped-hosts -m <MODULE> -i <INVENTORY_FILE>`

## Playbooks

Playbooks are YAML files that define a more complex processes than running individual commands or modules.

Here is an example playbook, which ensures that **Apache** is up-to-date and running on a RHEL/CentOS system (copied from [middlewareinventory.com](https://www.middlewareinventory.com/blog/ansible-playbook-example/#Ansible_Playbook_Example))

```YAML
---
  - name: Playbook
    hosts: webservers
    become: yes
    become_user: root
    tasks:
      - name: ensure apache is at the latest version
        yum:
          name: httpd
          state: latest
      - name: ensure apache is running
        service:
          name: httpd
          state: started
```

### Running an Ansible Playbook

`$ ansible-playbook -i <INVENTORY_FILE> <PLAYBOOK_FILE>`

## Galaxy

Quoting the [Galaxy Documentation homepage](https://galaxy.ansible.com/docs/) (and actually using block quotes as intended for once):

> ### About Galaxy
>
> Galaxy is a hub for finding and sharing Ansible content.
>
> Use Galaxy to jump-start your automation project with great content from the Ansible community. Galaxy provides pre-packaged units of work known to Ansible as Roles, and new in Galaxy 3.2, Collections.

### Installing Roles

Default path (requires root)

`# ansible-galaxy install <ROLE.ID>`

Alternate path (does not require root)

`$ ansible-galaxy install --roles-path <INSTALL/PATH> <ROLE.ID>`
