1. Download latest [Raspbian image](https://www.raspberrypi.org/downloads/raspbian/).

1. Prepare SD card for example using [https://github.com/balena-io/etcher](Etcher) on OSX.

1. Create empty file named `ssh` in root folder of the `boot` partition if the SD card to enable ssh login:

       $ touch /Volumes/boot/ssh