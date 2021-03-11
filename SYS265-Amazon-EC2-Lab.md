# Amazon Web Services: EC2 Lab

> **NEW PAGES:**
>
> [Making Linux Your Own: Change Account Username](https://github.com/eliminmax/cncs_journal/wiki/Change-Account-Username-(Linux))
>
> [Amazon EC2: Access Machines Remotely](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Access-Machines-Remotely-(RDP-and-SSH))
>
> [Amazon EC2: Firewall Management](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Firewall-Management)
>
> [Amazon EC2: Get Default Windows Password](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Get-Default-Windows-Password)
>
> **Added after submitting lab, because I felt like it and couldn't sleep:** [Amazon EC2: Dynamic DNS with YDNS.io](https://github.com/eliminmax/cncs_journal/wiki/Amazon-EC2:-Dynamic-DNS-with-YDNS.io)

## Working Notes

I managed to get this weeks lab done without any trouble, so I decided to make trouble for myself. What do I mean by that? After whizzing through the lab itself, I decided to change my username on the RHEL EC2 instance, and document it on this wiki, as the first of what I plan on making a series of pages added just for fun, titled **Making Linux Your Own**.

I also created a footer with a collabsible directory, using the info found [here](https://gist.github.com/joyrexus/16041f2426450e73f5df9391f7f7ae5f) to make it collapsible.

Additionally, instead of using the GitHub website's wiki editor, I decided to use GVim, with the [vim-instant-markdown](https://github.com/instant-markdown/vim-instant-markdown), [vim-gitgutter](https://github.com/airblade/vim-gitgutter) and [NERDTree](https://github.com/preservim/nerdtree) plugins, among several others.

> <details>
> <summary> Click for a full list of vim plug-ins I use </summary>
> <br><a href="https://github.com/junegunn/vim-plug">junegunn/vim-plug</a>
> <br><a href="https://github.com/tpope/vim-sensible">tpope/vim-sensible</a>
> <br><a href="https://github.com/terryma/vim-multiple-cursors">terryma/vim-multiple-cursors</a>
> <br><a href="https://github.com/itchyny/lightline.vim">itchyny/lightline.vim</a>
> <br><a href="https://github.com/junegunn/vim-easy-align">junegunn/vim-easy-align</a>
> <br><a href="https://github.com/itchyny/vim-cursorword">itchyny/vim-cursorword</a>
> <br><a href="https://github.com/itchyny/thumbnail.vim">itchyny/thumbnail.vim</a>
> <br><a href="https://github.com/itchyny/vim-highlighturl">itchyny/vim-highlighturl</a>
> <br><a href="https://github.com/itchyny/vim-grep">itchyny/vim-grep</a>
> <br><a href="https://github.com/preservim/nerdtree">preservim/nerdtree</a>
> <br><a href="https://github.com/dense-analysis/ale">dense-analysis/ale</a>
> <br><a href="https://github.com/junegunn/fzf">junegunn/fzf</a>
> <br><a href="https://github.com/junegunn/fzf.vim">junegunn/fzf.vim</a>
> <br><a href="https://github.com/airblade/vim-gitgutter">airblade/vim-gitgutter</a>
> <br><a href="https://github.com/vim-scripts/taglist.vim">vim-scripts/taglist.vim</a>
> <br><a href="https://github.com/tomasiser/vim-code-dark">tomasiser/vim-code-dark</a>
> <br><a href="https://github.com/instant-markdown/vim-instant-markdown">instant-markdown/vim-instant-markdown</a></details>
>
> Note: I have installed and uninstalled several plugins since writing this.

Lastly, and most headache-inducingly, (if that's even a real word), I decided to configure SSH so that if I was connection to the RHEL instance, it would automatically use the identity file, rather than making me specify it with the `-i` option. Unfortunately, because EC2 instances do not have static IPs, and because OpenSSH's ssh_config system does not support identifying hosts by CIDR notation, I was in a bit of a bind. The result was **[ec2-ssh-config.sh](https://github.com/eliminmax/cl-net-utils/blob/main/ec2-ssh-config.sh)**, which took longer than the lab itself to work on. It is based on the info in [this ServerFault answer](https://serverfault.com/a/1043429), and [this page in the AWS docs](https://docs.aws.amazon.com/general/latest/gr/aws-ip-ranges.html). What it does is download the json file with the AWS IP address ranges, filter the JSON file to get the list of EC2 ranges in CIDR notation, and save that to a file, then add a `Match` entry to ~/.ssh/config, which would check if the host is an IP address in any of the EC2 IP ranges, and provide the identify file if it is. It's a bit of a hack, and is entirely dependent on the `grepcidr` command to work, but I'm still proud of it.


![Image of GVIM Window](https://raw.githubusercontent.com/eliminmax/cncs_journal/master/wiki_images/sys265/ec2lab/GVim.png)
