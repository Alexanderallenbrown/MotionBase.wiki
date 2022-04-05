
#Scratch Page

This is a "holding tank" for links, thoughts, etc. that are not fully formed.

##Awesome Websites for Reference##

#####This one talks about a controller used for 6DOF###

[AMC1280USB](http://motionsim.blogspot.com/p/projects.html)

#####Here's one that's a whole forum of people wanting to build. Good info on motors and shtuff.###

[Motion Forum](http://motionsim.freeforums.net/)

[Motor choosing](http://motionsim.freeforums.net/thread/21/choosing-motors)

[Forum-recommended motors](http://www.automationdirect.com/adc/Shopping/Catalog/Motors/AC_Motors_-_General_Purpose_and_Inverter_Duty_(0.25_-_300HP)/AC_Motors-General_Purpose,_Rolled_Steel,_IronHorse_(0.33_-_2HP)/3-Phase_Motors,_56C_(0.33_-_2HP)/MTR-P75-3BD18)

[Forum-recommended amplifiers](https://www.driveswarehouse.com/p-2525-wj200-007sf.aspx)

[Forum-recommended Gearbox](http://www.automationdirect.com/adc/Shopping/Catalog/Power_Transmission_(Mechanical)/Aluminum_Worm_Gearboxes_(Speed_Reducers)/WGA-50M-080-H1)


# Udev rules for easy platform programming

by: AAB

The platform design consists of 7 arduinos... one which acts as a "coordinator," and 6 other "motor" arduinos that run the low-level motor control algorithm. When programming or modifying the platform, this is a lot of USB ports to keep track of. On a Linux system, it is possible to write "udev rules" for the operating system that result in each Arduino's serial port to be called by its name. We write these by finding the serial number of each arduino's FTDI usb-to-serial chip.

First, to find the serial number of a particular serial port USB0, type this into a terminal.

    $ udevadm info --attribute-walk --path=/sys/bus/usb-serial/devices/ttyUSB0

this will return something like:

    looking at parent device '/devices/pci0000:00/0000:00:14.0/usb1/1-8/1-8.4/1-8.4.7/1-8.4.7.2/1-8.4.7.2:1.0':
    KERNELS=="1-8.4.7.2:1.0"
    SUBSYSTEMS=="usb"
    DRIVERS=="ftdi_sio"
    ATTRS{bAlternateSetting}==" 0"
    ATTRS{bInterfaceClass}=="ff"
    ATTRS{bInterfaceNumber}=="00"
    ATTRS{bInterfaceProtocol}=="ff"
    ATTRS{bInterfaceSubClass}=="ff"
    ATTRS{bNumEndpoints}=="02"
    ATTRS{interface}=="FT231X USB UART"
    ATTRS{supports_autosuspend}=="1"

    looking at parent device '/devices/pci0000:00/0000:00:14.0/usb1/1-8/1-8.4/1-8.4.7/1-8.4.7.2':
    KERNELS=="1-8.4.7.2"
    SUBSYSTEMS=="usb"
    DRIVERS=="usb"
    ATTRS{authorized}=="1"
    ATTRS{avoid_reset_quirk}=="0"
    ATTRS{bConfigurationValue}=="1"
    ATTRS{bDeviceClass}=="00"
    ATTRS{bDeviceProtocol}=="00"
    ATTRS{bDeviceSubClass}=="00"
    ATTRS{bMaxPacketSize0}=="8"
    ATTRS{bMaxPower}=="90mA"
    ATTRS{bNumConfigurations}=="1"
    ATTRS{bNumInterfaces}==" 1"
    ATTRS{bcdDevice}=="1000"
    ATTRS{bmAttributes}=="a0"
    ATTRS{busnum}=="1"
    ATTRS{configuration}==""
    ATTRS{devnum}=="81"
    ATTRS{devpath}=="8.4.7.2"
    ATTRS{idProduct}=="6015"
    ATTRS{idVendor}=="0403"
    ATTRS{ltm_capable}=="no"
    ATTRS{manufacturer}=="FTDI"
    ATTRS{maxchild}=="0"
    ATTRS{product}=="FT231X USB UART"
    ATTRS{quirks}=="0x0"
    ATTRS{removable}=="unknown"
    ATTRS{serial}=="DN01DTW4"
    ATTRS{speed}=="12"
    ATTRS{urbnum}=="15"
    ATTRS{version}==" 2.00"

you will notice the "serial" field near the bottom. This is what we want. Once we have an identifying piece of information for this arduino's FTDI chip, we can tell the usb system to call it something other than "/dev/ttyUSB0" every time it's plugged in. For the motion base, we will call it "/dev/ttyUSB101" so that we're totally clear about what this Arduino does, and which code we should upload to it.

now, we will edit the udev "rules" for our ubuntu operating system by typing

    $sudo nano /etc/udev/rules.d/99-local.rules

which creates a new rules file. Inside the rules file, we paste the following:

    SUBSYSTEMS=="usb", ATTRS{serial}=="DN01DTW4", SYMLINK+="ttyUSB101"

and save. This should allow us 

to reload the udev rules type

    $sudo udevadm control --reload-rules
    $sudo udevadm trigger

when you plug in your device you should see your newly named device in the /dev/ folder.




##Getting Permission for ACM0

Get to the rules folder of Ubuntu's Udev daemon:
    $cd /etc/udev/rules.d

Then add a udev rules file that sets permissions for ACM0

Other option: Set Permission for ACM0 every time you plug in the arduino.

    $sudo chmod 666 /dev/ttyACM0

Unfortunately, you have to do this each time the arduino is plugged into the USB, but it'll work for now. In the future, it would be good to change permissions permanently so you don't have to do this each time, but this will work reliably. 