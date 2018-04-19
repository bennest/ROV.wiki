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

Ok so how do I know if it's worked? Going back to [original instructions](https://thepi.io/how-to-run-raspberry-pi-desktop-on-windows-or-macos/):

`sudo adduser pi vboxsf`

`sudo shutdown -h now`

To set up a shared folder, right-click on your virtual machines name and select Settings…, or press Ctrl+S with your virtual machine selected.

From the menu that opens, select Shared Folders.

Click the button with the green plus sign that adds a new shared folder.

From the Folder Path dropdown many, select Other… and then the folder you’d like to share. When you’re ready, click OK and check Auto-mount.

If you start your virtual machine again and launch the file manager, you should see your shared folder with the prefix “sf_” in the /media directory. Any file you put in that folder will also show up in the corresponding folder in/on your PC or Mac, and vice versa.

Ok that didn't work. Giving up on the shared folders, I don't really need them anyway.




