To block root logins via SSH:

0. as root or with `sudo`, open `/etc/ssh/sshd_config`

1. locate the entry `PermitRootLogin`. 

2. If it is commented, (i.e. if the line begins with `#`), uncomment it. If the full line is `PermitRootLogin yes`, change it to `PermitRootLogin no`.

3. Save and restart ssh with the command `/etc/init.d/sshd restart`.