edit and add wpa_supplicant config file:
`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`


    network={
        ssid="HomeOneSSID"
        psk="passwordOne"
        priority=1
        id_str="homeOne"
    }
    network={
        ssid="HomeTwoSSID"
        psk="passwordTwo"
        priority=2
        id_str="homeTwo"
    }

source : [Rpi](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)