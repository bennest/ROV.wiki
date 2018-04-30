# Set static IP address

Append `/etc/dhcpcd.conf` with:

```
interface wlan0
static ip_address=192.168.1.xxx/24
static routers=192.168.0.1
static domain_name_servers=192.168.1.1 8.8.8.8
```

Replace "xxx" with desired ip address. 

There are also instructions [here](https://somesquares.org/blog/2017/10/Raspberry-Pi-router/) about how to set up the Pi as a wireless router.
