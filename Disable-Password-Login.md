1. In the file ```/etc/ssh/sshd_config``` uncomment the following line and set the value to ```no```:

       PasswordAuthentication no

2. Restart the ```ssh``` deamon:

       $ sudo service ssh restart