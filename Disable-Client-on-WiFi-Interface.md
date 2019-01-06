# Disabling Wifi Client on Wifi Interface

Use the `nohook wpa_supplicant` option in `/etc/dhcpcd.conf`. If you don't want wpa_supplicant for wlan0 this would be:

```
interface wlan0
        nohook wpa_supplicant
```