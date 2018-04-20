#Setting up scratchClient

[Sourced from here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.install_operation)

```bash
cd ~
wget -O scratchClient.tar.gz http://heppg.de/download/scratchClient/scratchClient.tar.gz
tar xzf scratchClient.tar.gz
sudo chmod +r -R scratchClient/

sudo apt-get update
# these next two lines all modules were already up-to-date
sudo apt-get install python3-pip python3-dev python3-smbus 
sudo pip3 install tornado mako==1.0.6 spidev pyserial intelhex
```

