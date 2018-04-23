# First install dependencies

```bash
sudo apt-get install python3-pip python3-smbus
# sudo apt-get install python3-dev, supposedly already installed
sudo pip3 install tornado mako==1.0.6 spidev pyserial intelhex
```

# Setting up scratchClient

Note - this is the `Python3` version

[Sourced from here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.install_operation)

```bash
cd ~
wget -O scratchClient.tar.gz http://heppg.de/download/scratchClient/scratchClient.tar.gz
tar xzf scratchClient.tar.gz
sudo chmod +r -R scratchClient/
```
