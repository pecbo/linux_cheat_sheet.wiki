#### Reset root password

##### method 1  
At the boot loader (lilo or grub), enter the following boot option:  
`init=/bin/sh`  

The kernel will mount the root partition and init will start the bourne shell instead of rc and then a runlevel. Use the command passwd at the prompt to change the password and then reboot. Forget the single user mode as you need the password for that.
If, after booting, the root partition is mounted read only, remount it rw:

`mount -o remount,rw /`  
`passwd` or delete the root password (/etc/shadow)  
`sync; mount -o remount,ro /` sync before to remount read only  
`reboot`  

##### method 2  
Other Unixes might not let you go away with the simple init trick. The solution is to mount the root partition from an other OS (like a rescue CD) and change the password on the disk.  

* Boot a live CD or installation CD into a rescue mode which will give you a shell.
* Find the root partition with fdisk e.g. fdisk /dev/sda
* Mount it and use chroot:

`mount -o rw /dev/ad4s3a /mnt`  
`chroot /mnt` chroot into /mnt  
`passwd`  
`reboot`

##### Repair grub

Boot from a live cd, [find your linux partition under /dev and use fdisk to find the linux partion] mount the linux partition, add /proc and /dev and use grub-install /dev/xyz. Suppose linux lies on /dev/sda6:

`mount /dev/sda6 /mnt` mount the linux partition on /mnt  
`mount --bind /proc /mnt/proc` mount the proc subsystem into /mnt  
`mount --bind /dev /mnt/dev` mount the devices into /mnt  
`chroot /mnt` change root to the linux partition  
`grub-install /dev/sda` reinstall grub with your old settings