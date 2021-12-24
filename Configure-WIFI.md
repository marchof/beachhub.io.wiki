To automatically make the Rasperry Pi join a WIFI network add the following file to the boot partition:

    country=CH                   # 2-letter ISO country code
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    network={
        ssid="yourwifiname"      # add your network name
        scan_ssid=1              # required if the SSID is hidden
        psk="yourwifipasswort"   # add your network password here 
        key_mgmt=WPA-PSK
    }