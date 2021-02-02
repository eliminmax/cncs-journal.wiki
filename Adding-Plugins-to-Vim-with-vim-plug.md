> Vim (Vi IMproved) is a rather powerful text editor, and with the right plugins, it becomes even more powerful. Vim-plug is a rather simple and lightweight plugin manager - a plugin that can install, update, and remove plugins. This is how to set it up on a Linux system.

### Install and configure [vim-plug](https://github.com/junegunn/vim-plug)

0. Download vim-plug into the Vim autoload directory: `curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim`

1. Add the following to ~/.vimrc (create it if it doesn't exist):
``` vim
call plug#begin('~/.vim/plugged')

call plug#end()
```

### Add plugins

#### For plugins stored on GitHub:
Add the line `Plug '<github_user>/<repo>'` to ~/.vimrc, between the `plug#begin` and `plug#end` calls.
> Example: to add the plugin [lightline.vim by itchyny](https://github.com/itchyny/lightline.vim) (which I am a huge fan of), add the following to ~/.vimrc:
> ``` vim 
> call plug#begin('~/.vim/plugged')
> " Other plugins here
> Plug 'itchyny/lightline.vim'
> " Other plugins here
> call plug#end()
> ```

