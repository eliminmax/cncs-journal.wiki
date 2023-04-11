# SYS-265: Git and SSH

New Guides:
> **[Git: Installation and Basic Usage](./Utilities%3A-Git%3A-Basics)** 
>
> **[Linux: SSH](./Utilities%3A-Remote-Access%3A-SSH)**

Deleted **Linux: Block Root Login**, as it was made redundant by **[Linux: SSH](./Utilities%3A-Remote-Access%3A-SSH)**.

## Working Notes - original

For this week's lab, I had to set up several computers within the **eli.local** VM network to use **Git**, and make a shell script that would create a passwordless user, accessible over SSH with the right private key, and demonstrate that all of that worked. I used the Git repo that this wiki is attached to, and created the folder *[SYS265](https://github.com/eliminmax/cncs_journal/tree/master/SYS265)*\* to store it in. The closest thing to a hiccup was when I forgot to **cat** out *[secure-ssh.sh](https://github.com/eliminmax/cncs_journal/blob/master/SYS265/linux/centos7/secure-ssh.sh)*, and had to add an extra screenshot to my deliverable. That said, I'm quite proud of the quality of the **[Linux: SSH](./Utilities%3A-Remote-Access%3A-SSH) Quick Guide**, and of my [Docker-compose Gitea setup](https://github.com/eliminmax/cncs_journal/tree/master/SYS265/docker01).

### Edited in later:

Of course it wasn't that simple! Of course something had to go wrong at the last minute! And guess what - it was with this very file! I have a local clone of **https<nolink>://github<nolink>.com/eliminmax/cncs_journal.wiki.git** that I use to edit it, with three additional files: *.gitignore*, *template-quick-guides<nolink>.md*, and *template-working-notes<nolink>.md*. I made the latter two to serve as a framework for having a more consistent format on this wiki, and the former is to keep them from accidentally getting uploaded, when they're not actually meant to be wiki content.

Anyway, I managed to somehow write my **Working Notes** for the week to the template file, and the raw template to *SYS265-Lab-Git-and-SSH<nolink>.md*. Thankfully, I didn't lose it completely, and I was able to fix it without much trouble.
