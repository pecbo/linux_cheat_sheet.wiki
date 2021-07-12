### Permissions

Change permission and ownership with `chmod` and `chown`. The default umask can be changed for all users in /etc/profile for Linux or /etc/login.conf for FreeBSD. The default umask is usually 022. The umask is subtracted from 777, thus umask 022 results in a permission 0f 755.

`chmod [OPTION] MODE[,MODE] FILE` MODE is of the form [ugoa]*([-+=]([rwxXst]))  
`chmod 640 /var/log/maillog` Restrict the log -rw-r-----  
`chmod u=rw,g=r,o= /var/log/maillog` Same as above  
`chmod -R o-r /home/*` Recursive remove other readable for all users  
`chmod u+s /path/to/prog` Set SUID bit on executable (know what you do!)  
`find / -perm -u+s -print` Find all programs with the SUID bit  
`chown user:group /path/to/file` Change the user and group ownership of a file  
`chgrp group /path/to/file` Change the group ownership of a file  
```
chmod 640 `find ./ -type f -print` # Change permissions to 640 for all files
```
```
chmod 751 `find ./ -type d -print` # Change permissions to 751 for all directories
```

### Disk information