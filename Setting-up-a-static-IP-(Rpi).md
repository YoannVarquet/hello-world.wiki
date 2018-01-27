* edit the dhcpcd config file:

`sudo nano /etc/dhcpcd.conf`

or

`sudo vim /etc/dhcpcd.conf`

add the relevant lines:

Wired connection:

    interface eth0
    static ip_address=192.168.0.10/24
    static routers=192.168.0.1
    static domain_name_servers=192.168.0.1

Wireless connection:

    interface wlan0
    static ip_address=192.168.0.200/24
    static routers=192.168.0.1
    static domain_name_servers=192.168.0.1