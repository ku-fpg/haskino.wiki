# Arduino IDE
Amber Firmware is a standard Arduino sketch, so just open AmberFirmeware.ino in the Arduino IDE, and after setting your Arduino board type and your Arduino serial port in the IDE, you may build and upload it like any other sketch.

# Command Line
You may also use the command line to make Amber Firmware. To do so, you need to install Sudar Muthu's Arduino Makefile from https://github.com/sudar/Arduino-Makefile.  This should be installed at the kansas-amber/firmware directory level (i.e. such that you have a kansas-amber/firmware/Amber-Makefile directory). 
After installation of the Arduino Makefile package, update the firmware/AmberFirmware/Makefile for the type of board and the serial port you are using.  You can then build the firmware with 'make' from the firmware/AmberFirmware, clean it with 'make clean', and upload it to the Arduino with 'make upload'.  Build products will be in the firmware/AmberFirmware/build-*boardName* directory.