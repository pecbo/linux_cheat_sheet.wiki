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