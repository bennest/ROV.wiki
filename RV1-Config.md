# RV1 Configuration

17/4/18
Followed [these instructions](https://thepi.io/how-to-run-raspberry-pi-desktop-on-windows-or-macos/), using this image: `2017-11-16-rpd-x86-stretch.iso`

Took a snapshot called "Update-Upgrade" after the two sudo apt-get commands in Step 5 of the instrucions

Couldn't get these to run, did some research and found [this](https://unix.stackexchange.com/questions/286934/how-to-install-virtualbox-guest-additions-in-a-debian-virtual-machine):

`sudo echo deb http://ftp.debian.org/debian stretch-backports main contrib > /etc/apt/sources.list.d/stretch-backports.list`

`sudo apt update`

`sudo apt install virtualbox-guest-dkms virtualbox-guest-x11 linux-headers-$(uname -r)`

ok, that didn't work. Try this, same source but from **ximbal**'s answer:

`apt-get install build-essential module-assistant`

`m-a prepare`

Expand menu _Devices_ and click on _Insert Guest Additions CD image_...

`sudo sh /media/cdrom/VBoxLinuxAdditions.run`

`sudo reboot`

Ok so how do I know if it's worked? Going back to [original instructions](https://thepi.io/how-to-run-raspberry-pi-desktop-on-windows-or-macos/)




