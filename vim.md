## Save file with sudo
If you forget to open a new file with `sudo`, then you can use this command to save the editing file.

```
:w !sudo /bin/bash -c "cat > %"
% is the name of editing file
```