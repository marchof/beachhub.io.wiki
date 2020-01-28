Attach the external storage to your Raspberry Pi via USB. If you're using a Pi 4 make sure you use the blue USB 3.1 ports for better transfer rates.

Locate the device with the command `lsblk`:

    $ lsblk -o name,mountpoint,label,size,uuid
    NAME        MOUNTPOINT LABEL        SIZE UUID
    sda                                 1.8T
    └─sda1                 Samsung_T5   1.8T 2AF9-F49B
    mmcblk0                           119.1G
    ├─mmcblk0p1 /boot      boot         256M F661-303B
    └─mmcblk0p2 /          rootfs     118.8G 8d008fde-f12a-47f7-8519-197ea707d3d4

In this example we work with the not yet mounted device `sda1` and create a `ext4` filesystem on this device:

    $ sudo mkfs.ext4 /dev/sda1