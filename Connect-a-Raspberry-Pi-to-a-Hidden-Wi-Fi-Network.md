Use the following commands to connect a Raspberry Pi to a hidden WiFi network

``` bash
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
 
network={
        ssid="insert_your_hidden_SSID_here"
        scan_ssid=1
        psk="insert_your_wifi_password_here"
        key_mgmt=WPA-PSK
}
```

> __Note:__ Both `ssid` and `psk` parametersshould be in double quotes `"`.

