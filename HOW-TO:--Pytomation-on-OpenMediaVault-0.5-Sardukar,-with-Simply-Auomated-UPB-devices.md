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

Once we have that, the other thing we need to do is ensure our serial adapter is recognized and working.
Plug you PIM into an outlet, and connect the Trendnet rs-232 adapter to your pim, and then into the USB port.  We need to get the tty assigned, you can do this by running:

`dmesg | grep usb | grep tty`

and you should get a line similar to:

`[ 5522.649606] usb 2-5: pl2303 converter now attached to ttyUSB0`

Take note of that last string ttyUSB0.  We will need that when we get to creating a house script.  Most likely you will also have ttyUSB0 - at least that's what I got on every linux box I connected it to.


### Get Pytomation
As mentioned before, I did most of this as root.
Under root's home folder /root/ I created the directory pytomation/git.  

```
mkdir /root/pytomation

mkdir /root/pytomation/git

cd /git
```

Now let's get the source code:

` git clone git://github.com/zonyl/pytomation.git`

Finally we can resolve the python dependencies for pytomation.  Make sure you are in the pytomation directory created by git.  In this example `/root/pytomation/git/pytomation`  You will see a requirements.txt file.  That's the one we need.  Now run

`pip install -r requirements.txt`

Make sure there are no errors.


### Setup config.py for your server
The default config_example.py was fine for my installation except for the port.  First copy config_example.py to config.py.  
I made changes to the port to avoid conflicts, and set the device always send to true.  Setting that always send is optional.

Here is my relevant config
```
admin_user = 'pyto'
admin_password = 'mation'
http_address = "0.0.0.0"
# CHANGED PORT, as 8080  is used by a lot of things by default.
http_port = 8085   
http_path = "./pytomation_web"
telnet_port = None
loop_time = 1

#Also changed this value to True, as the status I get for devices did not seem to always be correct.
device_send_always = True
```

###Create a Basic House Script
So this example doesn't do anything fancy.  I have created a bunch of light devices, so that they will be represented in the web server and be enabled for control.  There is also a test link that is designed to turn off at a specific time in this example.  Finally I set a location, which eventually I'll use for night/day operations.  The documentation leaves a couple of things out that are needed for the webserver to function, in particular, the import of HTTPServer, and creating the HTTPServer object.

As for the rest of the information, you need to get that out of UPStart.  I'm assuming if you are reading this, you are familiar with UPStart, the UPB Configuration program that is windows only, and know how to get your network, and device ID's.  A hint, you can set the view in UPStart to list instead of icon.  I took a quick screenshot of that view, to make it easier to enter all my devices and links.  The below file does NOT have everything I have configured, but I'm in the middle of cleaning up my links which are a mess.

Now if you remember early on, we looked for a string ttyUSBx running dmesg.  This is where we use it in the line

'upb = UPB(Serial('/dev/ttyUSB0',4800))`


This file goes into the instances directory in your pytomation root.  In my examples this is /root/pytomation/git/instances

```
import select
from pytomation.interfaces import UPB, TCP, Serial, Stargate, NamedPipe, StateInterface, Command, HTTPServer

from pytomation.devices import Motion, Door, Light, Location, InterfaceDevice, Photocell, Generic, StateDevice, State, Attribute
web = HTTPServer() 
# replace /dev/ttyUSB0 with whatever you got out of dmesg.
upb = UPB(Serial('/dev/ttyUSB0',4800))

l_outsidePorchLight = Light(address=(67,30),devices=(upb),
               name="Outside Porch Light")

l_hallLight = Light(address=(67,31),devices=(upb),
               name="Hall Light")

l_livingFan = Light(address=(67,32),devices=(upb),
               name="Livingroom Fan")

l_diningChandelier = Light(address=(67,33),devices=(upb),
               name="Dining Room Chandelier")

l_officeOverhead = Light(address=(67,34),devices=(upb),
               name="Office Overhead")

l_diningFlood = Light(address=(67,35),devices=(upb),
               name="Dining Room Floods")

l_masterFan = Light(address=(67,36),devices=(upb),
               name="Master Bedroom Fan")

l_mainBathVanity = Light(address=(67,37),devices=(upb),
               name="Main Bath Vanity")


l_livingFlood = Light(address=(67,39),devices=(upb),
               name="Living Room Floods")

l_mainBathOverhead = Light(address=(67,40),devices=(upb),
               name="Main Bath Overhead")

l_barOverhead = Light(address=(67,41),devices=(upb),
               name="Bar Overhead")

l_denOverhead = Light(address=(67,43),devices=(upb),
               name="Den Overhead")


l_kitchenFlood = Light(address=(67,44),devices=(upb),
               name="Kitchen Flood")

l_kitchenOverhead = Light(address=(67,45),devices=(upb),
               name="Kitchen Overhead")


upb_link_all_on = Light(address=(67,10,"L"),
                        devices=(upb),
                        time={Attribute.TIME: "11:52am",
                              Attribute.COMMAND: Command.OFF
                              },
                        name="TestLink")

ph_standard = Location('<Put your own float value here>','<Put your own float value here>', 
                       tz="US/Eastern",
                       mode=Location.MODE.STANDARD,
                       is_dst=True)

def MainLoop(*args,**kwargs):
    pass
```


### Testing it out.
So now you should have your UPB PIM connected to the sever via USB to RS-232 adapter.  You also have your config.py in pytomation/pytomation/common directory.  Finally you should have your house.py in pytomation/instances. We're ready to test this before we install for general use.

navigate to your pytomation root directory and run:

`python ./pytomation.py`

Then point a browser at "http://MYNASIPADDRESS:8085" and you should get a webpage with your devices listed.  Depending on your configuration and devices not all buttons work.  In my own case, on, off, and toggle all worked as expected, the other buttons don't do anything, but then again, we haven't configured them to do anything so this works as expected.  Check a couple of devices, make sure they work.

### Persist your pytomation server
So now, everything should be running just fine.  However, once you close your ssh window to the NAS, pyto shuts down.  The wonderful thing is it already has init scripts etc.  So kill your test server and from the pytomation home run:

`./install.sh`

It will prompt you for a location, I was just fine with the default /home/pytomation.  Now pytomation will come up when you bounce your NAS.  FYI - All the configs and other things I did, were copied into the normal running location.  It MAY make sense to perform this installation before configuring things.  That way you will always have a clean local copy of the git repo.  