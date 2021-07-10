### Running kernel and system information

`uname -a` Get the kernel version  
`lsb_release -a` Full release info of any LSB distribution  
`cat /etc/SuSE-release` Get SuSE version  
`cat /etc/debian_version` Get Debian version  
`cat /etc/issue`

`uptime` Show how long the system has been running + load  
`hostname` system's host name  
`hostname -i` Display the IP address of the host. (Linux only)  
`man hier` Description of the file system hierarchy  
`last reboot` Show system reboot history

#### Hardware Informations

Kernel detected hardware  
`dmesg` Detected hardware and boot messages  
`lsdev` information about installed hardware  
`dd if=/dev/mem bs=1k skip=768 count=256 2>/dev/null | strings -n 8` Read BIOS

`cat /proc/cpuinfo` CPU model  
`cat /proc/meminfo` Hardware memory  
`grep MemTotal /proc/meminfo` Display the physical memory  
`watch -n1 'cat /proc/interrupts` Watch changeable interrupts continuously  
`free -m` Used and free memory (-m for MB)  
`cat /proc/devices` Configured devices  
`lspci -tv` Show PCI devices  
`lsusb -tv` Show USB devices  
`lshal` Show a list of all devices with their properties  
`dmidecode` Show DMI/SMBIOS: hw info from the BIOS

#### Load, statistics and messages

The following commands are useful to find out what is going on on the system.
`top` display and update the top cpu processes  
`mpstat 1` display processors related statistics  
`vmstat 2` display virtual memory statistics  
`iostat 2` display I/O statistics (2 s intervals)  
`ipcs -a` information on System V interprocess  
`tail -n 500 /var/log/messages` Last 500 kernel/syslog messages  
`tail /var/log/warn` System warnings messages see syslog.conf