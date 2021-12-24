To automatically make the Rasperry Pi join a WIFI network add a file `wpa_supplicant.conf` to the `boot` partition of your SD Card:

    country=CH                   # 2-letter ISO country code
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    network={
        ssid="yourwifiname"      # add your network name
        scan_ssid=1              # required if the SSID is hidden
        psk="yourwifipasswort"   # add your network password here 
        key_mgmt=WPA-PSK
    }

Remark: After successful configuration the `ssh` file will be automatically removed again