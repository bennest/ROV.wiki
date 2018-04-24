# Setting up i2c

## Installation

Enable i2c using `sudo raspi-config`.

`sudo modprobe i2c-dev` - recommended by [`scratchClient` doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c), but not by [Adafruit doco](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c).

add the following line to `/etc/modules` 

`i2c-bcm2708` - not sure if this is necessary

`sudo reboot -h now`

## Testing I2C

`sudo apt-get install i2c-tools` will give you `i2cdetect`, which is your friend.

Now this command will show you all the connected devices:

`sudo i2cdetect -y 1`