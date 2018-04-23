From laptop, created `/boot/ssh` as empty file

Created `/boot/wpa_supplicant.conf`:

```
country=AU
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="iiNet-34874F"
    scan_ssid=1
    psk="8573340F"
    key_mgmt=WPA-PSK
    priority=1
}

network={
    ssid="tenfold1"
    scan_ssid=1
    psk="0987654321"
    key_mgmt=WPA-PSK
    priority=2
}
```