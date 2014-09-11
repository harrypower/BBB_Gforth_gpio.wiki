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