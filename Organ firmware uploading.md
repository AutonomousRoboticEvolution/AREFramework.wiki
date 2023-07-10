## Instructions ##

* Install Arduino IDE: [https://ubuntu.com/tutorials/install-the-arduino-ide](https://ubuntu.com/tutorials/install-the-arduino-ide)
**NOTE: do not apt install arduino, that package is out of date**
* Plug the organ into your PC using the serial-to-USB cable
* Open either `sensor_firmware.ino` or `wheel_firmware.ino` from the git folder folder
 “evolutionary_robotics_framework/RobotController/Arduino files for organs” in the Arduino IDE
* For the sensor organ install via the [library manager](https://www.arduino.cc/en/Guide/Libraries) of arduino IDE the [VL53L0X](https://www.arduino.cc/reference/en/libraries/vl53l0x/) package.  
* In Arduino IDE, select `Tools->Board->Arduino Uno` and something with USB in it in `Tools->Port` (if you're not sure which port is correct, unplug the USB cable and see which port disappears from this list)
* Set the address to be unique for each organ. There is a list of [suitable addresses on drive](https://docs.google.com/spreadsheets/d/1KPiU4EwD2C32mzrQqdS410PTG0t8dsmUFpnXACR-FqI/edit). You set the address near the beginning of the code, look fora line like:
>\#define SLAVE_ADDRESS 0x30 // <=== THIS NEEDS TO BE SET FOR EACH UNIQUE ORGAN
* Click upload (the sideways arrow just under the File button in Arduino IDE).


## Notes ##
* There is a debugging flag `#define SERIAL_DEBUG_PRINTING`. If you leave this uncommented, you can have the organ plugged into the USB-to-serial cable and get debugging messages via the Arduino IDE serial monitor (ctrl-shift-M).

* The switch on the USB-to-serial converter connects the PC USB power to the organ. This should be on for uploading the code (when the organ is not plugged into anything else), but should be off if the organ is connected to the Head.

* this is what the usb-to-serial cable should look like:
![organ_usb_to_serial_connection.jpg](https://bitbucket.org/repo/Mrpk74e/images/412512873-organ_usb_to_serial_connection.jpg)


# Matteo alternative explanation:


In case you want to flash the firmware, follow this guide. The instructions are for the Joint organ, but it can easily adapted.

## Requirements
## Hardware requirements
- Programmer board 
    - (ON means power to the organ, OFF means the organ has power already)
- Organ to program
- Computer and usb cable

## Software Requirements
- Arduino IDE v1.8.19
    - [linux note] Flatpak version good, just allow all permissions on the serial port device with chmod
- Evoltuionary_robotics_framework repo

# Instructions
- Open Arduino IDE
    - Set the board (Tools -> Board) to “Arduino Uno”
    - Set the programmer (Tools -> Programmer) to “AVRISP mkII” (maybe not important)
- Find correct port (Tools -> Port), e.g. /dev/ttyUSB0
- Open the serial monitor (Tools -> serial monitor)
    - Set the BAUD rate TO 115200
- Open arduino files in evolutionary_robotics_framework/RobotController/Arduino files for Organs/
    - joint_calibration/joint_calibration.ino - program to find the limit and center values of the joints. Run only once to find the correct values.
    - joint_firmware/joint_firmare.ino
    - sensor_firmware/sensor_firmware.ino
    - wheel_firmware/wheel_firmware.ino
- Backup any calibration data from the serial monitor if necessary
    - If there is no calibration data available, generate it with the joint_calibration.ino program
        - K for finding minimum and maximum
        - [ ] to select the center
        - P to print the calibration values to the monitor
- Modify the code with the proper i2c port and optionally any calibration values
- Upload
- Validate the correct code is running from the serial monitor