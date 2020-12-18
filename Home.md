# Notes about our implementation of the Phenobox

* The newly designed Raspberry Pi GPIO driver board includes a MOSFET to control the LED illumination.
The MOSFET is switched on/off by the RPi GPIO13 pin. The illumination may be switched on/off by setting this GPIO to high/low respectively or the illumination may be controlled by pulse width modulation (PWM). For the PWM the use of the [pigpio library](http://abyz.me.uk/rpi/pigpio/python.html) library is recommended.\
pigpio is a client/server system that may be used to control Raspberry Pi's GPIO and supports hardware PWM.\
To make use of pigpio the server daemon needs to be running. To get it started on system boot pigpio provides a service file for systemd: `pigpio/util/pigpiod.service`. Copy that file to `/etc/init.d`, make it executable (`sudo chmod +x /etc/init.d/pigpiod`) and tell systemd to start the service on boot: `sudo systemctl enable pigpiod`. To only start `pigpiod` once: `sudo systemctl start pigpiod`\
This fork of Phenobox-System provides a simple script (`phenobox/phenobox/hardware_tests/illu_dim.py`) to demonstrate the use of pigpio to control illumination intensity.

* The LER10k-1- rotary table combined with the LECP6 Step Motor Controller from SMC used here require setup and parametrization. The motor controller module as an RJ-45 socket (CN4) used for this purpose. On that socket, the wire pair 1 carries an RS485 signal used for data exchange.