# Set static IP address

Append `/etc/dhcpcd.conf` with:

```
interface eth0
static ip_address=192.168.1.xxx/24
static routers=192.168.0.1
static domain_name_servers=192.168.1.1 8.8.8.8
```

Replace "xxx" with desired ip address. 

Append `/etc/network/interfaces` with:

```
auto wlan0
iface wlan0 inet manual