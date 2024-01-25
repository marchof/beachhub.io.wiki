# Write OS Image to SD Card

1. Download latest [Raspbian image](https://www.raspberrypi.org/software/operating-systems/).

1. Prepare SD card for example using [https://github.com/balena-io/etcher](Etcher) on OSX.


# Enable SSH Access

Create empty file named `ssh` in root folder of the `bootfs` partition if the SD card to enable ssh login:

    $ touch /Volumes/bootfs/ssh

Remark: After successful configuration the `ssh` file will be automatically removed again

# Create User

Since Raspbian Bullseye release of 2022-04-04 for security reasons there is no default user `pi` with default password `raspberry` any more. The user and its initial password has to be created by placing a file `userconf` in the `bootfs` partition of the SD card:

    <userid>:<hashedpassword>

The hashed password can be created with the following command line:

    $ echo 'mysecretpassword' | openssl passwd -stdin