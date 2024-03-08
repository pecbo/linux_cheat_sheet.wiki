Usually the package manager uses the proxy variable for http/ftp requests. In .bashrc:
```
export http_proxy=http://proxy_server:3128
export ftp_proxy=http://proxy_server:3128
```

### SuSE zypper - [cheat sheet](https://en.opensuse.org/SDB:Zypper_usage)
```
# zypper lr | grep backports         # List repos
# zypper ar -f http://repo REPO      # Add a new repo
# zypper refresh                     # Refresh repositorie
# zypper install vim                 # Install the package vim
# zypper -n install vim              # Install the package vim noninteractive
# zypper remove vim                  # Remove the package vim
# zypper info vim                    # Information about a package
# zypper search vim                  # Search packages with vim
# zypper update vim                  # Update vim package
```

### RPM based
```
# rpm -qa                            # List installed packages (RH, SuSE, RPM based)
# rpm -qa --last                     # List all recently updated packages
# rpm -ql package-name               # list the files for INSTALLED package
# rpm -qlp package.rpm               # list the files inside package
# rpm -i pkgname.rpm                 # install the package (RH, SuSE, RPM based)
# rpm -e pkgname                     # Remove package
```

### YUM - [cheat sheet](https://access.redhat.com/sites/default/files/attachments/rh_yum_cheatsheet_1214_jcs_print-1.pdf), [cheat sheet](https://www.cyberciti.biz/faq/rhel-centos-fedora-linux-yum-command-howto/)
```
# yum list available                 # List all available packages
# yum list installed                 # List all installed packages
# yum list all                       # List installed and available packages
# yum list kernel                    # List installed and available kernel packages

# yum info vi                        # List info about vi package
# yum deplist vi                     # List dependencies and packages providing them
# yum provides “*bin/top”            # Show package that contains top command
# yum search vi                      # Find packages with vi in name or description
# yum updateinfo security            # Get info on available security updates

# yum history list nginx             # History of a package
# yum history package-list nginx     # Complete history of a package
# yum history info 23                # Detailed information of ID #24

# yum grouplist                      # List names of installed and available package groups
# yum groupinfo “Web Server”         # See packages in Web Server group
# yum groupinstall “Web server”      # Install Web Server packages

# yum install vi                     # Install the vi package
# yum check-update                   # Query repositories for available package updates
# yum update                         # Update all packages with available updates
# yum update vi                      # Update the vi package (if available)
# yum update --security              # Apply security-related package updates
# yum update-to nginx-1.12.2-1.el7   # Update one or all packages to a particular version
# yum localinstall vi-1-1.el7.rpm    # Install vi package from local directory
# yum downgrade vi                   # Downgrade the vi package to an earlier version
# yum reinstall vi                   # Reinstall vi (to replace any deleted files)
# yum swap ftp lftp                  # Remove ftp package and install lftp package
# yum remove vi                      # Remove the vi package and dependencies

```

### Debian
```
# dpkg -l                            # Debian, Ubuntu
# apt-get update                     # First update the package lists
# apt-get install emacs              # Install the package emacs
# dpkg --remove emacs                # Remove the package emacs
# dpkg -S file                       # find what package a file belongs to
```

### Library path
Due to complex dependencies and runtime linking, programs are difficult to copy to an other system or distribution. However for small programs with little dependencies, the missing libraries can be copied over. The runtime libraries (and the missing one) are checked with `ldd` and managed with `ldconfig`.
```
# ldd /usr/bin/rsync                 # List all needed runtime libraries
# otool -L /usr/bin/rsync            # OS X equivalent to ldd
# ldconfig -n /path/to/libs/         # Add a path to the shared libraries directories
# ldconfig -m /path/to/libs/         # FreeBSD
# LD_LIBRARY_PATH                    # The variable set the link library path
```