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