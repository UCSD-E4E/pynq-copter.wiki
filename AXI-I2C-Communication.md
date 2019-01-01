# Overview
Being able to receive and utilize sensor data is important for any intelligent system. For the hexcopter to obtain its attitude in space, angular velocity, and altitude it must rely on input from our Adafruit BNO055 IMU and BME280 Barometer. 
To get this data, we first needed to establish communication with the sensors via I2C. The PYNQ-Z1 board already contains an Arduino style pinout, including the SCL and SDA pins required for I2C communication. This paper will discuss the AXI IIC Bus Interface required to obtain reading from the sensor via I2C, and how to send and receive messages using this interface.
# Interface
To get started, take a look at the [AXI IIC Bus Interface](https://www.xilinx.com/support/documentation/ip_documentation/axi_iic/v2_0/pg090-axi-iic.pdf) documentation referenced below. This is what will be used to start communication to and from any devices connected to the PYNQ board. 
In the I2C IIC bus you’ll be interfacing with the following:
* RX FIFO (reg. 0x10C) — where your received data will end up
* TX FIFO (reg. 0x108) — where you send commands you want to send on the I2C sda and scl lines
* Control Register (reg. 0x100) — where you can configure modes and settings for the I2C core
* Status Register (reg. 0x104) — where you can check if the bus is busy, and determine if any input was received by the FIFOs
* RX FIFO PIRQ (reg. 0x120) — where you can set the maximum size of the RX FIFO
* RX FIFO OCY (reg. 0x118) — where you can see the current size of the RX FIFO
* TX FIFO OCY (reg. 0x114) — where you can see the current size of the TX FIFO  

By using the above registers, you can simplify your I2C interactions to your sensors. All commands and responses will be sent via the RX and TX FIFOs in sequential order. So for example, if you’d like to request 6 bytes of data from a sensor at 0x28 with the data being at register 0x14, you’d do the following:
1. Write to the TX FIFO 0x150: In the documentation, you’ll see that you are sending 10 bit messages to your TX FIFO containing more than just the information you are trying to send across the SDA line. Expressed in binary, this is your stop bit, start bit, 7 bit message, read / write bit. So to send the address we are wanting to write to (with the data register address), we are sending to the TX FIFO 0101010000 or 0x150.
2. Write the data register address: 0x14.
3. Ask to read the requested data from the sensor: 0x151, with the read/write bit set to 1 for reading.
4. Send a message containing the amount of bytes expected to be returned with the stop bit. Send 0x206 to the TX FIFO.
5. Now you should be able to read the received bytes sequentially from the RX FIFO.
With the knowledge of how this core works, you can make modifications to get additional data, understand how the data is being received, as well as add entirely new sensors to the Sensor IP core.
# Function
The operation of this IP core is rather simple. It takes in for input and output the line to the IIC AXI interconnect module. We ask for and receive data from our IMU and barometer, compute the received data stream to the correct output format and  output data to be used by the normalizer IP core.
You will have to look at the data sheet  if you’d like to request additional data, or when interacting with a different sensor module to appropriately convert received raw values to their correct output format. The datasheet for the BNO055 (IMU) and BME280 (barometer) are included in the references.
# Additional Notes
Do note that if you are trying to use Jupyter Notebooks to interact with the AXI IIC interface, the setup and communication will be a bit different. You will need to take a look at some of the Jupyter Notebooks reference code included with the documentation turn in for reference. Though it would be kind to note that setup and utilization is much easier when working with an HLS core connected directly to the AXI IIC interface, rather than from Jupyter Notebooks to AXI IIC. Also, if you are experiencing any troubles getting started with I2C, I recommend using a logic analyser and an Arduino board to see exactly what is being sent and received from the sensors.
# References
https://www.xilinx.com/support/documentation/ip_documentation/axi_iic/v2_0/pg090-axi-iic.pdf
https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280_DS001-12.pdf
https://cdn-shop.adafruit.com/datasheets/BST_BNO055_DS000_12.pdf

*** 
Written by Zain Merchant  
Modified by Brennan Cain