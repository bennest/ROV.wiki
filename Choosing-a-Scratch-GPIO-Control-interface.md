## Criteria

Note that Scratch 2 is the offline version, going to need that

Criteria | ScratchGPIO (CimpleCy) | scratchClient | [Scratch 2 "Pi GPIO" extension](https://www.raspberrypi.org/blog/scratch-2-raspberry-pi/)
--|--|--|--
Comments | Seems to be two versions, [ScratchGPIO](http://simplesi.net/scratchgpio/scratch-raspberrypi-gpio/) and [Scratch2GPIO](http://simplesi.net/scratch2gpio/)||
Installation Instructions | [here](http://simplesi.net/scratch2gpio/)||
Blink Example 1.4 | ![](http://www.deviceplus.com/wp-content/uploads/2015/11/Scratch-GPIO-Script.png)[src](http://www.deviceplus.com/how-tos/raspberrypi-guide/raspberrypi_entry_010/)||Seems like it [supports PWM](https://github.com/raspberrypi/documentation/tree/master/usage/gpio/scratch1) and remote connections using Mesh?
Blink Example 2 | ![](http://www.deviceplus.com/wp-content/uploads/2015/11/Scratch-GPIO.png)[src](http://www.deviceplus.com/how-tos/raspberrypi-guide/raspberrypi_entry_010/)|[here](https://www.hackster.io/mjrobot/physical-computing-scratch-2-0-for-raspberry-pi-2d8c0a)|[here](https://github.com/raspberrypi/documentation/tree/master/usage/gpio/scratch2), but this doc doesn't rem
Motor control | [here](http://simplesi.net/scratchgpio/using-motors/)||
Supports servo control|[here](http://simplesi.net/servos/)|||
Supports software PWM?|[here](https://sparkfuneducation.com/how-to/scratch-gpio-control-guide.html)||
Can drive Adafruit 16-channel PWM module|[here again](htt|p://simplesi.net/servos/)|Documented [here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratch.client.adapters.i2c.pca9685)|
Does it support local camera|||
Does it support remote camera?|||
Does it support remote pi?|||

* Client setup

  * What setup/install does the client O/S require?

  * What configuration does the client require?

* Scratch setup

  * What setup/install does the Scratch O/S require?

  * What version and/or configuration does Scratch require?

  * How do you program the Scratch interface?

* How do you extend it?

* How to blink an LED recipe

* How to drive a servo recipe

#How it works
Aside from the direct interaction mentioned above, Scratch can also shout (called “broadcast”) to anything which is listening and can also hear (called “receive”) any other things which are shouting too.

The python program “scratch_gpio_handler.py” runs in the background and is set up to listen any of these broadcast messages and turn them into GPIO actions.
![](https://pihw.files.wordpress.com/2013/03/howwork13.png)[src](https://pihw.wordpress.com/lessons/rgb-led-lessons/rgb-led-lesson-2-scratch-gpio-getting-started/)

#GPIO Libraries

`GPIO Zero` running on `pigpio` supports remote machines, see [this](https://gist.github.com/bennuttall/572789b0aa5fc2e7c05c7ada1bdc813e). Think it doesn't work with scratch tho, see [here](https://gpiozero.readthedocs.io/en/stable/search.html?q=scratch&check_keywords=yes&area=default) .
