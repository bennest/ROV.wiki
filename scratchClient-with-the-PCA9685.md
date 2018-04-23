# scratchClient setup for the PCA9685

[Doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratch.client.adapters.i2c.pca9685) says:

> ## 6.3.5.  PCA9685 16-channel, 12-bit PWM LED controller

> The Adapter adapter.i2cAdapter.PWM_PCA9685 controls this device.

> See sample configuration scratchClient/config/config_PCA9685.xml

> In scratch, create variables 'channel_0', 'channel_1', .. 'channel_11'. The values are 0..100. Value 0 is no signal; 100 is full cycle filled.

> In scratch, create variables 'servo_0', 'servo_1', .. 'servo_11'. The values are 0..100. Value 0 is 1ms; 100 is 2ms in a 20ms period.

> The PCA9865 has 12 bit resolution, which is not challenged with values from scratch in range 0..100. This value is choosen for consistency with other adapters.

# Launching scratchClient

[Doco](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratch.remote.sensor.protocol) says:

> When 'remote sensor connections' in scratch are enabled, scratch opens a port 42001 and waits for clients to connect.

Instructions on enabling RSC [here](https://en.scratch-wiki.info/wiki/Remote_Sensor_Connections). Note that this works for Scratch 1.4 on the Pi, if you want to use Scratch in a browser see section below.

Then launch `scratchClient`:

`cd ~/scratchClient`

`sudo python3 src/scratchClient.py -config config/config_PCA9685.xml`

Seems like `-guiRemote` flag is deprecated.

# Remote Connected Scratch

> ## 9.7.2.  Enable remote connection (without user interaction)

>When a project uses remote connection, this is stored in the project file and enabled again when project is reloaded. Unfortunately, there is some user interaction needed to enable it.

> In newer scratch releases for raspberry (e.g. 2015-11-11), there is a config file setting which bypasses this dialog.

> `remoteconnectiondialog = 0`

> Look for file home/pi/.scratch.ini and add this statement. If this file is not available, just create it.

## 9.7.1. Start scratch into presentation mode
What is this:

Starting scratch into presentation mode can be done on RaspberryPi by adding the 'presentation' keyword to the command line.

scratch presentation [scriptname]
When starting scratch from a background process then add the X display

scratch presentation [scriptname] -display :0
This will be needed when you 'remote login' to a linux system.

Starting with 'presentation'-flag also issues a green-flag-event.

# Connecting to Scratch in a browser

Use [ScratchX](http://scratchx.org/#scratch) per [this doco](http://heppg.de/ikg/wordpress/?cat=10)
# Scratch 2

Some info on how remote connections work [here](http://scratched.gse.harvard.edu/discussions/computer-science-education/how-can-i-connect-scratch-using-python)