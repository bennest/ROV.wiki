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

