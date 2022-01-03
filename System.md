### Running kernel and system information

```
# uname -a                                  # Get the kernel version (and BSD version)
# lsb_release -a                            # Full release info of any LSB distribution
# cat /etc/SuSE-release                     # Get SuSE version
# cat /etc/debian_version                   # Get Debian version
```
```
# uptime                                    # Show how long the system has been running + load
# hostname                                  # system's host name
# hostname -i                               # Display the IP address of the host. (Linux only)
# man hier                                  # Description of the file system hierarchy
# last reboot                               # Show system reboot history
```

### Hardware Information

Kernel detected hardware  
```
# dmesg                                     # Detected hardware and boot messages
# lsdev                                     # information about installed hardware
# dd if=/dev/mem bs=1k skip=768 count=256 2>/dev/null | strings -n 8 # Read BIOS
```
```
# cat /proc/cpuinfo                         # CPU model
# cat /proc/meminfo                         # Hardware memory
# grep MemTotal /proc/meminfo               # Display the physical memory
# watch -n1 'cat /proc/interrupts'          # Watch changeable interrupts continuously
# free -m                                   # Used and free memory (-m for MB)
# cat /proc/devices                         # Configured devices
# lspci -tv                                 # Show PCI devices
# lsusb -tv                                 # Show USB devices
# lshal                                     # Show a list of all devices with their properties
# dmidecode                                 # Show DMI/SMBIOS: hw info from the BIOS
```

### Load, statistics and messages

The following commands are useful to find out what is going on on the system.
```
# top                                       # display and update the top cpu processes
# top -c -b -o +%MEM | head -n 22           # processes sorted by memory usage
# mpstat 1                                  # display processors related statistics
# vmstat 2                                  # display virtual memory statistics
# iostat 2                                  # display I/O statistics (2 s intervals)
# systat -vmstat 1                          # BSD summary of system statistics (1 s intervals)
# systat -tcp 1                             # BSD tcp connections (try also -ip)
# systat -netstat 1                         # BSD active network connections
# systat -ifstat 1                          # BSD network traffic through active interfaces
# systat -iostat 1                          # BSD CPU and and disk throughput
# ipcs -a                                   # information on System V interprocess
# tail -n 500 /var/log/messages             # Last 500 kernel/syslog messages
# tail /var/log/warn                        # System warnings messages see syslog.conf
```

### Runlevels

Once booted, the kernel starts `init` which then starts `rc` which starts all scripts belonging to a runlevel. The scripts are stored in /etc/init.d and are linked into /etc/rc.d/rcN.d with N the runlevel number.  
The default runlevel is configured in /etc/inittab. It is usually 3 or 5:

```
# grep default: /etc/inittab                                         
id:3:initdefault:
```

The actual runlevel can be changed with init. For example to go from 3 to 5:
```
# init 5                                    # Enters runlevel 5
```
0       Shutdown and halt
1       Single-User mode (also S)
2       Multi-user without network
3       Multi-user with network
5       Multi-user with X
6       Reboot

Use `chkconfig` to configure the programs that will be started at boot in a runlevel.

```
# chkconfig --list                          # List all init scripts
# chkconfig --list sshd                     # Report the status of sshd
# chkconfig sshd --level 35 on              # Configure sshd for levels 3 and 5
# chkconfig sshd off                        # Disable sshd for all runlevels
```
Debian and Debian based distributions like Ubuntu or Knoppix use the command `update-rc.d` to manage the runlevels scripts. Default is to start in 2,3,4 and 5 and shutdown in 0,1 and 6.

```
# update-rc.d sshd defaults                 # Activate sshd with the default runlevels
# update-rc.d sshd start 20 2 3 4 5 . stop 20 0 1 6 .  # With explicit arguments
# update-rc.d -f sshd remove                # Disable sshd for all runlevels
# shutdown -h now (or # poweroff)           # Shutdown and halt the system
```

### systemd

#### Working with services
```
# systemctl --type=service                  # List all services
# systemctl --type=service --state=active   # List all active services
# systemctl --type=service --state=running  # List all running services

# systemctl is-active service               # Check if the service is running
# systemctl is-enabled service              # Check if the service is enabled on boot
# systemctl is-failed service               # Check if the service is failed to start
# systemctl stop service                    # Stop a running service
# systemctl start service                   # Start a service
# systemctl restart service                 # Restart a running service
# systemctl reload service                  # Reload all config files in service
# systemctl daemon-reload                   # Reload changed unit files
# systemctl status service                  # See if service is running/enabled
# systemctl --failed                        # Shows services that failed to run
# systemctl reset-failed                    # Resets any units from failed state
# systemctl enable service                  # Enable a service to start on boot
# systemctl disable service                 # Disable service--won’t start at boot
# systemctl show service                    # Show properties of a service (or other unit)
# systemctl edit service                    # Create snippit to drop in unit file
# systemctl edit --full service             # Edit entire unit file for service
# systemctl -H host status network          # Run any systemctl command remotely
```

#### Viewing log messages
```
# journalctl                                # Show all collected log messages
# journalctl -u service                     # See service messages
# journalctl -f                             # Follow messages as they appear
# journalctl -k                             # Show only kernel messages
```

#### Changing System States
```
# systemctl reboot                          # Reboot the system (reboot.target)
# systemctl poweroff                        # Power off the system (poweroff.target)
# systemctl emergency                       # Put in emergency mode (emergency.target)
# systemctl default                         # Back to default target (multi-user.target)
```

#### Viewing systemd Information
```
# systemctl list-dependencies               # Show a unit’s dependencies
# systemctl list-sockets                    # List sockets and what activates
# systemctl list-jobs                       # View active systemd jobs
# systemctl list-unit-files                 # See unit files and their states
# systemctl list-units                      # Show if units are loaded/active
# systemctl get-default                     # List default target (like run level)
```

### Kernel modules

```
# lsmod                                     # List all modules loaded in the kernel
# modprobe isdn                             # To load a module (here isdn)
```