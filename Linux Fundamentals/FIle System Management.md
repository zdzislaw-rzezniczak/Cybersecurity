sudo fdisk -l


systems or partitions to be automatically mounted when the system boots, you can define them in the  /etc/fstab

mount

USB Mount
sudo mount /dev/sdb1 /mnt/usb
cd /mnt/usb && ls -l

sudo umount /mnt/usb


Use the lsof command to list the open files on the file system.

lsof | grep HTB-student

lsblk -a