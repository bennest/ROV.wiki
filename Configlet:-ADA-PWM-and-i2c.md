#Setting up i2c, from [here](http://www.heppg.de/ikg/administration/pi/scratchClient/doc/html/scratchClient.html#scratchClient.operation.installation.i2c).

Doc says `sudo apt-get install python-smbus`, Pi says it's already up to date

Enabled i2c using `sudo raspi-config`, got this:

`pi@r7:~ $ modprobe: ERROR: ../libkmod/libkmod.c:586 kmod_search_moddep() could not open moddep file '/lib/modules/4.14.30-v7+/modules.dep.bin'`

[It may be system changes waiting for a reboot after updates.](https://askubuntu.com/questions/459296/could-not-open-moddep-file-lib-modules-3-xx-generic-modules-dep-bin-when-mo)


