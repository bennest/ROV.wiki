# RV2 Configuration

17/4/18
Followed [these instructions](https://thepi.io/how-to-run-raspberry-pi-desktop-on-windows-or-macos/), using this image: `2017-11-16-rpd-x86-stretch.iso`

Now to disable X11, try either

* `sudo update-rc.d lightdm disable` or

* `sudo systemctl set-default multi-user.target`

Options to emulate GPIO:

* [Option 1](https://roderickvella.wordpress.com/2016/06/28/raspberry-pi-gpio-emulator/)

* Same as [this](https://sourceforge.net/projects/pi-gpio-emulator/)?

* Or [this](https://sourceforge.net/projects/rpigpioemulator/)



Try [this](https://create.withcode.uk/python/A3) as a test program to drive pins on or off:
