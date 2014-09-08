The list of files in this repo and there uses: <br>
BBB_GPIO_lib.fs <br>
This is the Beagle Bone Black GPIO library for Gforth.  Includes basic wrapper functions that you use in Gforth that access the TI soc via mmap function in C code.<br>
clean-myBBBGPIO-lib <br>
This is a basic bash script that removes the files that make up the shared library that is created when you first use BBB_GPIO_lib.fs.  Use this script when and if you make changes to BBB_GPIO_lib.fs so a new shared library can be created.<br>

