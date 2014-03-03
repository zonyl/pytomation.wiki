# Introduction
This how to describes how to setup and run pytomation on OpenMediaVault 0.5.x(sardukar).  Since OMV is based off of debian, this should also work for other debian based distributions, although some of the package dependencies might be different for your application.

***

## HARDWARE
For my setup I am using the following hardware
* HP Microserver n40L - small AMD64 based server.  It is configured as a NAS, however all pytomation and related stuff is done straight on the system disk, so storage options should not matter
* [Trendnet](http://trendnet.com/products/proddetail.asp?prod=150_TU-S9&cat=49) tu-s9 usb to serial adapter
* Simply Automated RS-232 PIM module
* A whole lot of US-11 and US-2 Simply Auomated dimmer/light modules

***

## Software
* OpenMediaVault 0.5.4 (0.5.x should be fine)
* pytomation - latest git pull on 3/4/2014

***

## The setup
### Prepare your OMV environment
NOTE:  I was lazy and did most things as root - despite this being a terrible thing to do in general.  However, I can't see any reason this can't be done as any user you wish to create.

Now I am extremely paranoid about killing my NAS, so first thing I did was use clonezilla to create a backup of my system disk.  It is beyond the scope of this how-to for the whole clonezilla thing, but if you are not familiar with it, I highly recommend using tuxboot.
Install OS Dependencies
These can be installed using adt-get install <package name>.  My OMV build was fairly clean, with only the nut and the transmission plugins installed.  None of these should affect the required dependencies.
* python-dev
* git
* python-serial
* python-pip
* build-essential
### Get Pytomation
As mentioned before, I did most of this as root.
Under root's home folder /root/ I created the directory pytomation/git.  

`mkdir /root/pytomation`

`mkdir /root/pytomation/git`

`cd /git`

Now let's get the source code:

` git clone git://github.com/zonyl/pytomation.git`

Finally we can resolve the python dependencies for pytomation.  Make sure you are in the pytomation directory created by git.  In this example `/root/pytomation/git/pytomation`  You will see a requirements.txt file.  That's the one we need.  Now run

`pip install -r requirements.txt`

Make sure there are no errors.


### Setup config.py for your server
TO BE CONTINUED SHORTLY...