# Setting up i2c

Enable i2c using `sudo raspi-config`, got this:

`sudo modprobe i2c-dev` - recommended by [`scratchClient` doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c), but not by [Adafruit doco](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c).

`sudo reboot`

add the following line to `/etc/modules` 

`i2c-bcm2708` - added, not sure if this is necessary

## Testing I2C

`sudo apt-get install i2c-tools` will give you `i2cdetect`, which is your friend.

Now this command will show you all the connected devices:

`sudo i2cdetect -y 1`

# Setting up the Adafruit 16 Channel Servo Driver

Hooking it up instructions [here](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/hooking-it-up)

![PCA9685 Hookup](https://cdn-learn.adafruit.com/assets/assets/000/001/720/original/raspberry_pi_ServoSketch.png?1396775653)

## Python sample code install instructions [here](https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/using-the-adafruit-library)

`git clone https://github.com/adafruit/Adafruit_Python_PCA9685.git`

`cd Adafruit_Python_PCA9685`

`sudo python3 setup.py install`

`cd examples`

Edited `simpletest.py` to use servos `14` and `15` instead of `0`, then saved as `simpletest_ben.py` and...

**It worked!**

Now on to Scratch...

