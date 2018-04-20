Enabled VNC server via `sudo raspi-config`

Followed [these](https://raspberrypi.stackexchange.com/questions/63586/how-to-set-vnc-security-settings-using-ssh-no-security-types-supported-server) instructions to modify VNC server security settings so it would work with TigerVNC:

1. Edit the config file in `/root/.vnc/config.d/vncserver-x11` by adding the following lines at the end of the file:

    `Authentication=VncAuth`

    `Encryption=AlwaysOff` 

    `Password=e0fd0472492935da`


2. Restart the server

This will set the authentication with the password: foobar. In order to change the password,
`vncpasswd -service`

Common commands for Raspbian Jessie (which is based on Debian 8, and uses systemd) are:

* To start VNC Server now: `sudo systemctl start vncserver-x11-serviced.service`

* To start VNC Server at next boot, and every subsequent boot: `sudo systemctl enable vncserver-x11-serviced.service`
* To stop VNC Server: `sudo systemctl stop vncserver-x11-serviced.service`
* To prevent VNC Server starting at boot: `sudo systemctl disable vncserver-x11-serviced.service`

So I changed the display resolution from the GUI over TigerVNC, then it told me it had to reboot for the changes to take effect, I said OK, but it didn’t come up on the network after a soft reboot.
Hard rebooted it, had to leave it a while before switching it back on, but it came up again eventually.
