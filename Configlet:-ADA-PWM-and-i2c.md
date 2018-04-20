# Setting up i2c, from [here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c).

Doc says `sudo apt-get install python-smbus`, Pi says it's already up to date

Enabled i2c using `sudo raspi-config`, got this:

`pi@r7:~ $ modprobe: ERROR: ../libkmod/libkmod.c:586 kmod_search_moddep() could not open moddep file '/lib/modules/4.14.30-v7+/modules.dep.bin'`

[Rebooting seems to fix it.](https://askubuntu.com/questions/459296/could-not-open-moddep-file-lib-modules-3-xx-generic-modules-dep-bin-when-mo)

`sudo modprobe i2c-dev` - recommended by [`scratchClient` doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c), but not by [Adafruit doco](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c).

'sudo apt-get install -y i2c-tools', but Pi says already most recent version. Might need to do this on the Pi Zero.

`sudo reboot`

# Testing I2C

Now when you log in you can type the following command to see all the connected devices

`sudo i2cdetect -y 1`


