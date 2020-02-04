Attach the external storage to your Raspberry Pi via USB. If you're using a Pi 4 make sure you use the blue USB 3.1 ports for better transfer rates.

Locate the device with the command `lsblk`:

    $ lsblk -o name,mountpoint,label,size,uuid
    NAME        MOUNTPOINT LABEL        SIZE UUID
    sda                                 1.8T
    └─sda1                 Samsung_T5   1.8T 2AF9-F49B
    mmcblk0                           119.1G
    ├─mmcblk0p1 /boot      boot         256M F661-303B
    └─mmcblk0p2 /          rootfs     118.8G 8d008fde-f12a-47f7-8519-197ea707d3d4

Create a `ext4` filesystem on the device `sda1`:

    $ sudo mkfs.ext4 /dev/sda1

Set a label for the device:

    $ sudo e2label /dev/sda1 DATA

Create mount point:

    $ sudo mkdir /mnt/data

Add new line to `/etc/fstab` and reboot:

    LABEL=DATA  /mnt/data  ext4  defaults,noatime,nofail  0  2
