# Notes about our implementation of the Phenobox

* [Check the Wiki of the original repo](https://github.com/Gregor-Mendel-Institute/PhenoBox-System/wiki).

* The newly designed Raspberry Pi GPIO driver board includes a MOSFET to control the LED illumination.
The MOSFET is switched on/off by the RPi GPIO13 pin. The illumination may be switched on/off by setting this GPIO to high/low respectively or the illumination may be controlled by pulse width modulation (PWM). For the PWM the use of the [pigpio library](http://abyz.me.uk/rpi/pigpio/python.html) library is recommended.\
pigpio is a client/server system that may be used to control Raspberry Pi's GPIO and supports hardware PWM.\
To make use of pigpio it's server daemon needs to be running. To get it started on system boot pigpio provides a service file for systemd: `pigpio/util/pigpiod.service`. Copy that file to `/etc/init.d`, make it executable (`sudo chmod +x /etc/init.d/pigpiod`) and tell systemd to start the service on boot: `sudo systemctl enable pigpiod`. To only start `pigpiod` once: `sudo systemctl start pigpiod`\
This fork of Phenobox-System provides a simple script (`phenobox/phenobox/hardware_tests/illu_dim.py`) to demonstrate the use of pigpio to control illumination intensity.

* The LER10k-1- rotary table combined with the LECP6 Step Motor Controller by SMC used here requires setup and parametrization. SMC provides a [software](https://www.smcworld.com/download/ja/ctrl/data/EN(Ver1200)a.zip) running under Windows to do that task. To communicate with the motor controller SMC sells an adapter cable to be plugged into RJ-45 (CN4) socket.\
As it turns out the communication with the controller is done by RS-485. On the CN4 socket, the wire pair 1 carries the RS485 signal used for data exchange. The wire pair may be easily identified as one of it's wires carries a voltage of around 4V.\
The pinout of the CN4 socket is not documented by SMC, so the functions of the other pins are not known to me. But the two RS-485 wires plus shield are enough to communicate and do the parametrization.\
But full control of the actuator is not possible that way as there is probably an additional signal needed to release emergency stop or similar state.\
This fork of the Phenobox-repo adds the [parametrization data file and the position data file](https://github.com/llozi/PhenoBox-System/tree/master/phenobox/LER10K_LECP6/Drive_Setup) which may be loaded to the motor controller using the SMC software.\
[Motor Controller (LECP6) Documentation](https://www.smcworld.com/assets/manual/en-jp/files/JXCx-OMT0011.pdf)\
[Rotary Table Actuator (LER10K-1-R16P1) Documentation](https://www.smcworld.com/assets/manual/en-jp/files/LER0-OM00303.zip)\
(size 10, high torque, 360°, with 1.5m flexible type motor cable, for LECP6 PNP controller, 1.5m I/O cable)\
[Controller - Actuator Wiring Documentation](https://www.smcworld.com/assets/manual/other/files/haisen-lecp6a6-en.pdf)

* Instead of the Canon DSLR used in the original system we use a Nikon D5600.

* Some of the Raspberry Pi's hardware functions may be configured by the `/boot/config.txt` file which is read by the kernel when starting.\
One thing that may be done there is setting up the initial GPIO pin functions.\
The following two lines in `/boot/config.txt` set the GPIO pins to initial states as they are needed in our setup:
```
gpio=4,12=pu
gpio=5,6,7,13,17,18,19,22,23,24,25,26,27=op,dl
```
`pu` means, pin is an input with pull-up.
`op,dl` means, pin is an output driven low.\
see [Raspberry Pi GPIO control in config.txt](https://www.raspberrypi.org/documentation/configuration/config-txt/gpio.md) for details.

* It might be appropriate to build `libgphoto2` from sources, like it is done here. But this probably is not necessary as Raspbian offers a package.\
see [Raspberry Pi DSLR Camera Control](https://pimylifeup.com/raspberry-pi-dslr-camera-control/) for a recipe how to do that.

* Create camera hardware database file and rules for `udev` (should be necessary only if libgphoto2 is built from sources):\
`/usr/local/lib/libgphoto2/print-camera-list udev-rules version 201 group plugdev mode 0660 | sudo tee /etc/udev/rules.d/90-libgphoto2.rules`
`/usr/local/lib/libgphoto2/print-camera-list hwdb | sudo tee /etc/udev/hwdb.d/20-gphoto.hwdb`

* The camera, besides offering the capability to be remote controlled via the USB connection, it also offers some storage containing the picture files taken. Usually this storage gets automatically mounted, which prevents the use of remote control.\
The automount functionality is provided by `gvfsd-gphoto2`.\
I didn't find out yet, the proper way to prevent `gvfs-gphoto2-volume-monitor` and `gvfsd-gphoto2` from getting started and the camera's USB getting claimed. When no X-session is started these should not get started aswell.\
see e.g. [this dicussion](https://github.com/gphoto/gphoto2/issues/181)\
One way to prevent the camera's USB claimed by gvfs, is to disable auto-mount completely in the Preferences -> Volume Management. Or edit `~/.config/pcmanfm/LXDE-pi/pcmanfm.conf` to:
```
[volume]
mount_on_startup=0
mount_removable=0
```
see: [Disable automount](https://www.raspberrypi.org/forums/viewtopic.php?t=91677#p641130)


## phenobox_standalone

To make the Phenobox photobox usable without the web services proposed by the original authors, a variant called `phenobox_standalone` has been implemented.

The phenobox_standalone variant uses python3, [jim-easterbrook's libgphoto2 binding to python3](https://github.com/jim-easterbrook/python-gphoto2)...

It also adds a SIGUSR1 handler which can be used to simulate a start button press to be able to invoke a photo capture procedure remotely.
The command to remotely invoke the capture procedure could look as follows: \
`` kill -USR1 `ps ax -o pid,cmd | grep '^ *[[:digit:]]\+ *python3 phenobox_standalone.py production_config.ini' | sed -n -e 's/^[[:space:]]*\([[:digit:]]\+\) .*$/\1/p'` ``

## TODO

* The phenobox software crashes with a call stack trace when the phenopipe server is not setup properly. The phenobox software should catch any exceptions and put itself back into a clean starting state instead.

* Integrate the use of PWM to control the LED illumination into phenobx software. 