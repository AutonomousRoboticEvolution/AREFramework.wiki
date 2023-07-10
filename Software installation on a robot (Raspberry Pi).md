## SD card image ##
There is an image on the google drive (folder 50.10) that you can use and not have to bother with all the steps below. You will just need to sort out the networking and IP address.

Follow the instructions in this [link](https://medium.com/platformer-blog/creating-a-custom-raspbian-os-image-for-production-3fcb43ff3630) to create a new image.

## Basic Setup ##
Starting from standard download of a new Raspberry Pi OS image.
First, set use `sudo Raspi-config` to:

* Advanced -> expand filesystem (to fill the SD card)
* set the hostname to something unique, e.g. `are-robot-1`
* change the password to `arerobot`
* enable the ic2 and ssh interfaces
* set the Wifi SSID (e.g. in BRL to `swarm-lab` with no password)

Then set the IP address to a unique static value, starting at 192.168.20.101, by editing `/etc/dhcpcd.conf` to add (or the equivalent for your network setup):
```
interface wlan0

static ip_address=192.168.2.100/24
static routers 192.168.2.254
static domain_name_servers=192.168.2.254
```

Finally, set up ssh access without needing a password, if you would like, by running this from the computer from which you want access (e.g. your laptop or the RoboFab PC): `ssh-copy-id -i $HOME/.ssh/id_rsa.pub pi@192.168.2.101`

## Summary of dependencies ##

* libdlibxx - [link](https://github.com/m-renaud/libdlibxx)
* Boost (apt package libboost-all-dev)
* Eigen 3 (apt package libeigen3-dev)
* NN2 (please put this code in modules) - [link](https://github.com/LeniLeGoff/nn2)
* OpenCV
* wiringPi (not preinstalled for Raspberry Pi OS Bullseye) (http://wiringpi.com)
* zmq (https://github.com/MonsieurV/ZeroMQ-RPi)

## Installation step-by-step instructions ##

install apt packages:
```
sudo apt install libboost-all-dev libeigen3-dev
```

### Install libdlibxx ###
```
cd ~/Downloads
git clone https://github.com/m-renaud/libdlibxx.git
cd libdlibxx
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local  .. # you can install somewhere else if you'd like, but this is default
make
sudo make install
```
### Install NN2 ###
```
git clone https://github.com/LeniLeGoff/nn2
```
This library has headers only, so there is no need to be compiled or installed. 
And this is a module of the framework:
```
cd /are/folder/modules/
ln -s /path/to/nn2
```
Then in the CMakeLists.txt of the modules folder, add the following line:
```
add_subdirectory(nn2)
```

### Install OpenCV ###
Follow the " Build with opencv_contrib" instructions here:
https://docs.opencv.org/4.x/d7/d9f/tutorial_linux_install.html

(or maybe https://qengineering.eu/install-opencv-4.5-on-raspberry-pi-4.html)

### Install wiringPi ###
From http://wiringpi.com/wiringpi-updated-to-2-52-for-the-raspberry-pi-4b/

```
cd /tmp
wget https://project-downloads.drogon.net/wiringpi-latest.deb
sudo dpkg -i wiringpi-latest.deb
```

Check with `gpio -v`

### Install zmq ###
```
sudo -i
echo "deb http://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/xUbuntu_18.04/ ./" >> /etc/apt/sources.list
wget https://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-stable/xUbuntu_18.04/Release.key -O- | apt-key add
apt update
apt install libzmq3-dev libzmqpp-dev
```

### Download the framework ###
Either clone the git (if the pi has internet access):
```
sudo apt install git
git clone git@bitbucket.org:autonomousroboticsevolution/evolutionary_robotics_framework.git
```
Or, if you the pi does not have internet access, you can copy it from another computer on the network. For example, if your PC's IP address is `192.168.2.253`, username `robofab` and has the framework downloaded (and on the correct branch etc) to `\home\robofab\evolutionary_robotics_framework`, then:
```
rsync -azP --exclude=.git/ --exclude=build/ robofab@192.168.2.253:/home/robofab/evolutionary_robotics_framework/ /home/pi/evolutionary_robotics_framework
```

### Install the framework ###
Note this step requires a lot of RAM, and so will fail on the Pi A+ in the head organ.
```
cd ~/evolutionary_robotics_framework
mkdir build && cd build
cmake -DRASPBERRY=1 ..
make
```

## To launch the server on the pi: ##
```
/home/pi/evolutionary_robotics_framework/build/PhysicalER/are-pi-server
```

## Auto-run at boot ##
Add the following line to `/etc/rc.local`:
> /home/pi/evolutionary_robotics_framework/build/PhysicalER/are-pi-server  &

However, I'm not sure this is helpful when testing/debugging.