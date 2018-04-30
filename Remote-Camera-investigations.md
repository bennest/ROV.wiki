# Get remote camera streaming working

From [here](https://www.raspberrypi.org/forums/viewtopic.php?t=130996) I managed to get the camera working after a lot of research! There is firmware bug on the revision 2 Raspberry whereby if I2C is enabled in the config (as mine was) the camera won't work. Disable it and run raspistill -d 40000 (in terminal).

Perhaps use `raspistill`? Seems like there's a preview (continuous) mode, not sure where it sends the video stream or how it would work remotely. Discussion [here](https://www.raspberrypi.org/forums/viewtopic.php?p=454138).

Can use `scratchClient` to [execute Linux commands](https://lb.raspberrypi.org/forums/viewtopic.php?t=135026).

Consider ZoneMinder to handle the streams? [Here](http://zoneminder.blogspot.com.au/p/rasbpeery-pi-zero-camera.html)'s an article on how to set it up.

There's a nice video at: [https://www.raspberrypi.org/help/camera-module-setup/]







