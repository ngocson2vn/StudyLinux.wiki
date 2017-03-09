## Set directories
mkdir ~/.vim/.backup ~/.vim/.swp ~/.vim/.undo

Now, put these lines in your vimrc file.

set undodir=~/.vim/.undo// . 
set backupdir=~/.vim/.backup// . 
set directory=~/.vim/.swp// . 

the "//" at the end of each directory means that file names will be built from the complete path to the file with all path separators substituted to percent "%" sign. This will ensure file name uniqueness in the preserve directory.

Alternatively you can turn them off, putting this in your vimrc file:

set nobackup

set noswapfile

## Save file with sudo
If you forget to open a new file with `sudo`, then you can use this command to save the editing file.

```
:w !sudo /bin/bash -c "cat > %"
% is the name of editing file
```