# Basic setup

Flashed from `2018-04-18-raspbian-stretch-lite.img`

applied [Configlet: ssh wpa_supplicant](https://github.com/bennest/ROV/wiki/Configlet:-ssh-wpa_supplicant)

Used `sudo raspi-config` to:
* change `pi` password to `piy`
* change hostname to `r3`

`sudo apt-get update`

`sudo apt-get upgrade`

# Enable i2c

Applied [Configlet: i2c setup](https://github.com/bennest/ROV/wiki/Configlet:-i2c-setup)

Applied [Configlet: scratchClient setup](https://github.com/bennest/ROV/wiki/Configlet:-scratchClient-setup)

Running Scratch on the Pi 2 (`192.168.1.4`)

Launched with:

`sudo python3 ~/scratchClient/src/scratchClient.py -config ~/scratchClient/config/config_PCA9685.xml`

Lo and behold, `2018-04-23 15:31:58,599 [INFO] __main__ - 1221: Connected to Scratch`!

And yes, motor test worked too!
