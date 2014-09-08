Notes on using i2c on Beagle Bone Black:<br>
`i2cdetect -l` <br>
This will show you a list of i2c devices on your BBB like the following: <br>
`i2c-0   i2c             OMAP I2C adapter                        I2C adapter` <br>
`i2c-1   i2c             OMAP I2C adapter                        I2C adapter` <br>
The i2c devices get enumerated with names that do not follow TI's Technical reference manual so you need to find there addresses and compare them with the TRM as follows:<br>
`ls -l /sys/bus/i2c/devices/i2c-*`<br>
This will produce : <br>
`lrwxrwxrwx 1 root root 0 Apr 23 20:49 /sys/bus/i2c/devices/i2c-0 -> ../../../devices/ocp.3/44e0b000.i2c/i2c-0`<br>
`lrwxrwxrwx 1 root root 0 Apr 23 20:49 /sys/bus/i2c/devices/i2c-1 -> ../../../devices/ocp.3/4819c000.i2c/i2c-1`<br>
Notice the address of i2c-0 and i2c-1 are 44e0b000 and 4819c000.  Those addresses are the addresses in the Technical reference manual (spruh73k.pdf is the name of the one i used to confirm but note it is 4700 pages plus).  The upshot of this is i2c-1 is really i2c-2 from the soc's point of view.  Now you know what pin this can be used on if you look in the BBB schematics.  This is P9_19 and P9_20 for the i2c-2 scl and sda functions. <br>
After hooking up an i2c device you can find its address from the devices data sheet but most times it is shifted right one bit.  You can get the BBB to tell you the devices address as follows:<br>
`i2cdetect -r 1` 
This is going to show the most common addresses connected to i2c-1 from linux point of view but it is i2c-2 from the SOC's point of view or the P9_19 and P9_20 connections point of view.  You should see something like this:<br>
`WARNING! This program can confuse your I2C bus, cause data loss and worse!` <br>
`I will probe file /dev/i2c-1 using read byte commands.` <br>
`I will probe address range 0x03-0x77.` <br>
`Continue? [Y/n] y` <br>
`     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f` <br>
`00:          -- -- -- -- -- -- -- -- -- -- -- -- --` <br>
`10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --` <br>
`20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --` <br>
`30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --` <br>
`40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --` <br>
`50: -- -- -- -- UU UU UU UU -- -- -- -- -- -- -- --` <br>
`60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --` <br>
`70: -- -- -- -- -- -- -- 77` <br>
Notice the warning!  It is real because some devices can be reset or locked when they are accessed this way!<br>
This example shows a device at address 0x77 and that device is in my case a BMP180 pressure temperature sensor!  The `UU` means those addresses were skipped because linux has some devices in use at those addresses.