# OVERVIEW
This document will go over how to use the system. We will begn with how to assemble the system that we used. Next, we will explain how to turn on the system to run. Finally, we will explain how to edit the software. 
# ASSEMBLY
## Chassis
Before your UAV can fly, you need to build it. In our project, we used an F550 Flamewheel, but you should feel free to use any chassis and propulsion system you would like. Build the drone per the instructions. Something you should keep in mind is the electrical system for supplying power to the PYNQ board (5v USB or 9v barrel plug) and the RC Receiver (5v for us).
## RC Receiver
We used a Tarantus RC with an FrSky X8R receiver. We used the 8 ports to each connect to a single pin on the PYNQ board with a common ground. A good way to connect everything you need to the PYNQ board is through the use of the Arduino pins using a shield like this. See RC Receiver IP documentation.
## IMU
We used an Adafruit Absolute Orientation sensor. The imu_driver IP is currently completely reliant on this sensor. Feel free to use another sensor, but be prepared to implement your owmn driver. This core is connected to 3v power and the SCL and SDA pins of the arduino ports. See imu_driver IP documentation.
## Barometer
We used a BME280. The barometer IP is completely dependent on this sensor but feel free to implement your own. We have not integrated this IP into the controller as of yet. If you do so, please fork and submit a pull request. This sensor is also connected to the SCL and SDA pins as well as 3v and GND. See Barometer IP documentation.

***

Written by Brennan Cain
