# Disabling Wifi Client on Wifi Interface

Use the `nohook wpa_supplicant` option in `/etc/dhcpcd.conf`. If you don't want wpa_supplicant for wlan0 this would be:

``` bash
sudo nano /etc/dhcpcd.conf
```

```
interface wlan0
        nohook wpa_supplicant
```