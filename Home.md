# Hardware

* [PS/2 RFID Reader](http://www.adafruit.com/products/923)

* [PS/2 Wired Connector](http://www.adafruit.com/products/804)

* Arduino Mega

* Arduino Ethernet Shield

* [9V 1A Power Supply](http://www.adafruit.com/product/63) 


# Software

When a User scans their RFID card the '/rfid/' lookup endpoint is called.  If a User is found their User ID is written to the channel, otherwise an empty string is written.

To compile the code you must have the [ArduinoRC library](https://github.com/CMU-Robotics-Club/arduinorc) and [Arduino PS/2 Keyboard library](http://playground.arduino.cc/Main/PS2Keyboard) installed.

The device is netreg'd for CMU's network under the RC account as `frontdoor`.  