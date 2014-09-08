Notes on using i2c on Beagle Bone Black:<br>
`i2cdetect -l` <br>
This will show you a list of i2c devices on your BBB like the following: <br>
`i2c-0   i2c             OMAP I2C adapter                        I2C adapter` <br>
`i2c-1   i2c             OMAP I2C adapter                        I2C adapter` <br>
The i2c devices get enumerated with names that do not follow TI's Technical service manual so you need to find there addresses and compare them with the TSM as follows:<br>
`ls -l /sys/bus/i2c/devices/i2c-*`<br>
This will produce : <br>
`lrwxrwxrwx 1 root root 0 Apr 23 20:49 /sys/bus/i2c/devices/i2c-0 -> ../../../devices/ocp.3/44e0b000.i2c/i2c-0`<br>
`lrwxrwxrwx 1 root root 0 Apr 23 20:49 /sys/bus/i2c/devices/i2c-1 -> ../../../devices/ocp.3/4819c000.i2c/i2c-1`<br>

