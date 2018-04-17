# RV2 Configuration

17/4/18
Followed [these instructions](https://thepi.io/how-to-run-raspberry-pi-desktop-on-windows-or-macos/), using this image: `2017-11-16-rpd-x86-stretch.iso`

Now to disable X11, try either
* `sudo update-rc.d lightdm disable` or
* `sudo systemctl set-default multi-user.target`
