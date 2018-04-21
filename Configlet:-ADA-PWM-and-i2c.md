# Setting up i2c

[Recipe here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c).

Doc says `sudo apt-get install python-smbus`, Pi says it's already up to date

Enabled i2c using `sudo raspi-config`, got this:

`pi@r7:~ $ modprobe: ERROR: ../libkmod/libkmod.c:586 kmod_search_moddep() could not open moddep file '/lib/modules/4.14.30-v7+/modules.dep.bin'`

[Rebooting seems to fix it.](https://askubuntu.com/questions/459296/could-not-open-moddep-file-lib-modules-3-xx-generic-modules-dep-bin-when-mo)

`sudo modprobe i2c-dev` - recommended by [`scratchClient` doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c), but not by [Adafruit doco](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c).

`sudo apt-get install -y i2c-tools`, but Pi says already most recent version. Might need to do this on the Pi Zero.

`sudo reboot`

Adafruit doco says to do `sudo nano /etc/modprobe.d/raspi-blacklist.conf` and comment out `blacklist i2c-bcm2708`, but on my Pi that module wasn't blacklisted.

add the following lines to `/etc/modules` 

`i2c-dev` - was already there 

`i2c-bcm2708` - added

## Testing I2C

Now when you log in you can type the following command to see all the connected devices

`sudo i2cdetect -y 1`

and... it's not working.

Adding `dtparam=i2c1=on` to `/boot/config.txt` per the instructions [here](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c), still no dice.

Repatched everything in the board setup, still no action.

Added `KERNEL=="i2c-[0-7]",MODE="0666"` to the new file `/etc/udev/rules.d/90-i2c.rules` per [these instructions, step 4.]()https://blogs.ncl.ac.uk/francisfranklin/2014/03/23/using-i2c-with-the-raspberry-pi-step-1-modules-and-packages/

# Setting up the Adafruit 16 Channel Servo Driver

Hooking it up instructions [here](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/hooking-it-up)

## Python sample code install instructions [here](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/using-the-adafruit-library)

# Setting up i2c

[Recipe here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c).

Doc says `sudo apt-get install python-smbus`, Pi says it's already up to date

Enabled i2c using `sudo raspi-config`, got this:

`pi@r7:~ $ modprobe: ERROR: ../libkmod/libkmod.c:586 kmod_search_moddep() could not open moddep file '/lib/modules/4.14.30-v7+/modules.dep.bin'`

[Rebooting seems to fix it.](https://askubuntu.com/questions/459296/could-not-open-moddep-file-lib-modules-3-xx-generic-modules-dep-bin-when-mo)

`sudo modprobe i2c-dev` - recommended by [`scratchClient` doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c), but not by [Adafruit doco](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c).

`sudo apt-get install -y i2c-tools`, but Pi says already most recent version. Might need to do this on the Pi Zero.

`sudo reboot`

Adafruit doco says to do `sudo nano /etc/modprobe.d/raspi-blacklist.conf` and comment out `blacklist i2c-bcm2708`, but on my Pi that module wasn't blacklisted.

add the following lines to `/etc/modules` 

`i2c-dev` - was already there 

`i2c-bcm2708` - added, not sure if this is necessary

## Testing I2C

Now when you log in you can type the following command to see all the connected devices

`sudo i2cdetect -y 1`

and... it's not working.

## Tried some things

Adding `dtparam=i2c1=on` to `/boot/config.txt` per the instructions [here](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c), still no dice.

Repatched everything in the board setup, still no action.

Added `KERNEL=="i2c-[0-7]",MODE="0666"` to the new file `/etc/udev/rules.d/90-i2c.rules` per [these instructions, step 4.](https://blogs.ncl.ac.uk/francisfranklin/2014/03/23/using-i2c-with-the-raspberry-pi-step-1-modules-and-packages/)

Turns out I had it hooked up to the `SCLK` pin instead of the `SCL` pin. Fixed that and then it worked. with `i2cdetect`.

Consequently not sure which, if any, steps in this section were actually necessary.

# Setting up the Adafruit 16 Channel Servo Driver

Hooking it up instructions [here](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/hooking-it-up)

## Python sample code install instructions [here](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/using-the-adafruit-library)

`git clone https://github.com/adafruit/Adafruit_Python_PCA9685.git`

`cd Adafruit_Python_PCA9685`

`sudo python3 setup.py install`

`cd examples`

Edited `simpletest.py` to use servos `14` and `15` instead of `0`, then saved as `simpletest_ben.py` and...

**It worked!**

Now on to Scratch...

