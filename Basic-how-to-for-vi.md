> While I have been using Linux desktop (elementary, then Ubuntu, now Kubuntu) on-and-off for a few years now, and I have used **vi** on occasion, I have always had to look up how to do basic things every time I used it. When I first wrote this guide, I generally preferred gedit or Kate with various plugins to any console-based text editors, and had defaulted to the beginner-friendly **nano** when editing through any sort of console. Starting today, I'm going to switch from **nano** to **vi** as my go-to console-based text editor. Here are some of the things I've had to look up, due to **vi**'s unintuitive user interface

## Switching between modes

* **command mode**: press the escape key to switch to **command mode**.
* **ex mode**: while in **command mode**, type `:`.
* **insert mode**: while in **command mode** type `i`.

## Command mode navigation

| key | effect |
|-|-|
| `h`, `left arrow` | move cursor left |
| `j`, `up arrow` | move cursor up |
| `k`, `down arrow` | move cursor down |
| `l`, `right arrow` | move cursor right |

## Useful ex mode commands
| command | effect |
|-|-|
|`q`| quit vi |
|`w`| 'write out' / save |
|`wq`, `x`| save and quit |
|`q!`| quit without saving |
|`r <file>`| read in **file** |
|`w <file>`| write to **file** |
|`w! <file>`| overwrite **file** |

***

Sources:
* https://www.cyberciti.biz/faq/save-file-in-vi-vim-linux-apple-macos-unix-bsd/
* https://kb.iu.edu/d/adxz