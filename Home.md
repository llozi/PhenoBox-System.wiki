# Notes about our implementation of the Phenobox

* [Check the Wiki of the original repo](https://github.com/Gregor-Mendel-Institute/PhenoBox-System/wiki).

* The newly designed Raspberry Pi GPIO driver board includes a MOSFET to control the LED illumination.
The MOSFET is switched on/off by the RPi GPIO13 pin. The illumination may be switched on/off by setting this GPIO to high/low respectively or the illumination may be controlled by pulse width modulation (PWM). For the PWM the use of the [pigpio library](http://abyz.me.uk/rpi/pigpio/python.html) library is recommended.\
pigpio is a client/server system that may be used to control Raspberry Pi's GPIO and supports hardware PWM.\
To make use of pigpio it's server daemon needs to be running. To get it started on system boot pigpio provides a service file for systemd: `pigpio/util/pigpiod.service`. Copy that file to `/etc/init.d`, make it executable (`sudo chmod +x /etc/init.d/pigpiod`) and tell systemd to start the service on boot: `sudo systemctl enable pigpiod`. To only start `pigpiod` once: `sudo systemctl start pigpiod`\
This fork of Phenobox-System provides a simple script (`phenobox/phenobox/hardware_tests/illu_dim.py`) to demonstrate the use of pigpio to control illumination intensity.

* The LER10k-1- rotary table combined with the LECP6 Step Motor Controller by SMC used here requires setup and parametrization. SMC provides a [software](https://www.smcworld.com/download/ja/ctrl/data/EN(Ver1200)a.zip) running under Windows to do that task. To communicate with the motor controller SMC sells an adapter cable to be plugged into RJ-45 (CN4) socket.\
As it turns out the communication with the controller is done by RS-485. On the CN4 socket, the wire pair 1 carries the RS485 signal used for data exchange.\
The pinout of the CN4 socket is not documented by SMC, so the functions of the other pins are not known to me. But the two RS-485 wires plus shield are enough to communicate and do the parametrization.\
But full control of the actuator is not possible that way as there is probably an additional signal needed to release emergency stop or similar state.\
This fork of the Phenobox-repo adds the [parametrization data file and the position data file](https://github.com/llozi/PhenoBox-System/tree/master/phenobox/LER10K_LECP6/Drive_Setup) which may be loaded to the motor controller using the SMC software.\
[Motor Controller (LECP6) Documentation](https://www.smcworld.com/assets/manual/en-jp/files/JXCx-OMT0011.pdf)\
[Rotary Table Actuator (LER10K-1-R16P1) Documentation](https://www.smcworld.com/assets/manual/en-jp/files/LER0-OM00303.zip)\
(size 10, high torque, 360°, with 1.5m flexible type motor cable, for LECP6 PNP controller, 1.5m I/O cable)\
[Controller - Actuator Wiring Documentation](https://www.smcworld.com/assets/manual/other/files/haisen-lecp6a6-en.pdf)

* Instead of the Canon DSLR used in the original system we use a Nikon D5600.

*

## TODO

* The phenobox software crashes with a call stack trace when the phenopipe server is not setup properly. The phenobox software should catch any exceptions and put itself back into a clean starting state instead.
