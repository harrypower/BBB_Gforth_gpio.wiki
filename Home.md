# The list of files in this repo and there uses: <br>
## BBB_GPIO_lib.fs <br>
This is the Beagle Bone Black GPIO library for Gforth.  Includes basic wrapper functions that you use in Gforth that access the TI soc via mmap function in C code.<br>
## clean-myBBBGPIO-lib <br>
This is a basic bash script that removes the files that make up the shared library that is created when you first use BBB_GPIO_lib.fs.  Use this script when and if you make changes to BBB_GPIO_lib.fs so a new shared library can be created.  Use this as follows: `sudo clean-myBBBGPIO-lib`<br>
## device_tree_README<br>
Basic explanation of that fact that this code does not manage device tree overlays at all.  It is suggested you used bonescript function pinMode() and getPinMode() to add a device tree overlay for the pins you want to work with but in this readme there is a web page address that produces the information also. <br>
## dth_11_22_bbb.fs <br>
This is a Gforth program that is run as root or via sudo that will read the dth11 or dth22 sensors.  Note however due to the non determinacy of userspace programs doing any time sensitive operations this code performs poorly.  It seems to only get the error free values once every 100 readings and each reading needs 2 seconds between readings so this means it is all but useless.  It however does show the BBB_GPIO_lib.fs code in action!<br>
## BBB_I2C_lib.fs <br>
This is a i2c library for i2c functionality in Gforth.  Includes basic wrapper functions for most i2c read and write functions.  The words allow creation of an i2c handle and that handle is used by all the other words that do the reading and writing.  This allows many i2c devices to be talked to at once.  <br>
## clean-myBBBi2c-lib <br>
This is a basic bash file that will removed the files that make up the shared library for i2c functions.  This file is used as follows: `sudo ./clean-myBBBi2c-lib` Use this to removed the shared library if you are modifying the library to add or change functions. <br>
## BMP180_i2c.fs <br>
This is a Gforth program that will read the BMP180 and BMP85 sensors for temperature and pressure readings.  The sensor is an i2c device so this program uses the BBB_I2C_lib.fs file.  Currently the sensor needs to be on pins P9_19 and P9_20 for i2c2_scl and i2c2_sda functions but the program could be modified to work on other i2c ports.  Note however the device tree would need to be setup for other pins.  The default behavior of BBB is that the i2c2 port is setup and is usable.  See the my other wiki page for info on i2c related stuff! <br>
## HTU21D_i2c.fs <br>
This is a Gforth program that will read the HTU21D sensor for temperature and humidity!  The sensor is an i2c device so this program uses BBB_I2C_lib.fs file.  Currently the sensor needs to be on pins P9_19 and P9_20 for i2c2_scl and i2c2_sda functions but the program could be modified to work on other i2c ports.  Note however the device tree would need to be setup for other pins.  The default behavior of the BBB is that the i2c2 port is setup and usable! <br>
## htu21d-object.fs <br>
This is a Gforth object code using object.fs model provided by Gforth.  This object can be used to get the temperature and humidity in a program by using the methods show at the bottom of the file.  The object can be dynamically created on the heap with heap-new word or in the dictionary with dict-new.  The code needs to be run as root just like the rest of this BBB Gforth code!