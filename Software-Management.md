Usually the package manager uses the proxy variable for http/ftp requests. In .bashrc:
```
export http_proxy=http://proxy_server:3128
export ftp_proxy=http://proxy_server:3128
```

### SuSE zypper - [ cheat sheet]: https://en.opensuse.org/SDB:Zypper_usage
```
# zypper lr | grep backports         # List repos
# zypper ar -f http://repo REPO      # Add a new repo
# zypper refresh                     # Refresh repositorie
# zypper install vim                 # Install the package vim
# zypper -n install vim              # Install the package vim noninteractive
# zypper remove vim                  # Remove the package vim
# zypper info vim                    # Information about a package
# zypper search vim                  # Search packages with vim
# zypper update vim                  # Search packages with vim
```