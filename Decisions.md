## Vimrc Don'ts

**Never set `set excr`**

For project specific `.vimrc` files, you'll need to configure vim to read `.vimrc` file in current directory.
`set excr` enables this, and it's recommended that you use this in conjunction with `set secure`. Unfortunately,
`set secure` is useless because of the following:
> On Unix this option is only used if the ".vimrc" or ".exrc" is not owned by you. -- [doc](https://vimdoc.sourceforge.net/htmldoc/options.html#'secure')

An example of how this could be dangerous is if you git clone a project with a malicious `.vimrc` file. The system will
think that you own this file even though you didn't author it.

Open [issue](https://github.com/vim/vim/issues/1015).
