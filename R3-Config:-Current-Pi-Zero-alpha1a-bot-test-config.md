Imaged from `2018-04-18-raspbian-stretch-lite.img`

Applied configlet [`ssh/wpa_supplicant`](https://github.com/bennest/ROV/wiki/Configlet:-ssh-wpa_supplicant) from PC-mounted SD card `/boot` directory

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo raspi-config`:

* Changed `hostname` to `alpha1a`

* Change pi user password to `piy`

* enabled `i2c`

Applied configlet: [`i2c Setup`](https://github.com/bennest/ROV/wiki/Configlet:-i2c-setup)

Applied configlet: [`scratchClient setup, py3 version`](https://github.com/bennest/ROV/wiki/Configlet:-scratchClient-setup,-py3-version)

Python test of the `PCA9685` board was a winner!






