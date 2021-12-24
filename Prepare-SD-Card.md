1. Download latest [Raspbian image](https://www.raspberrypi.org/software/operating-systems/).

1. Prepare SD card for example using [https://github.com/balena-io/etcher](Etcher) on OSX.

1. Create empty file named `ssh` in root folder of the `boot` partition if the SD card to enable ssh login:

       $ touch /Volumes/boot/ssh

   Remark: After successful configuration the `ssh` file will be automatically removed again
