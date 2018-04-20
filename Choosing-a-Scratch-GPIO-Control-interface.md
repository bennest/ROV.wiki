## Criteria

Criteria | ScratchGPIO (CimpleCy) | scratchClient
--|--|--
Comments | Seems to be two versions, [ScratchGPIO](http://simplesi.net/scratchgpio/scratch-raspberrypi-gpio/) and [Scratch2GPIO](http://simplesi.net/scratch2gpio/)|
Installation Instructions | [here](http://simplesi.net/scratch2gpio/)|
Blink Example 1.4 | ![](http://www.deviceplus.com/wp-content/uploads/2015/11/Scratch-GPIO-Script.png)[src](http://www.deviceplus.com/how-tos/raspberrypi-guide/raspberrypi_entry_010/)|
Blink Example 2 | ![](http://www.deviceplus.com/wp-content/uploads/2015/11/Scratch-GPIO.png)[src](http://www.deviceplus.com/how-tos/raspberrypi-guide/raspberrypi_entry_010/)|
Supports servo control||
Supports software PWM?||
Can drive Adafruit 16-channel PWM module||
Does it support local camera||
Does it support remote camera?||
* Does it support remote pi?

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