# Overview
Communication is an important aspect in any system. The CPU must be able to interact with the FPGA, the user must be able to command the hexcopter, the PYNQ board must talk to the motors, and the IP cores must talk to each other. This document provides information on each of these channels, how we implemeted the communication, and optimizations we used to ensure security and speed.
# Port Types
There are several types of port which an IP may have. These ports utilize different protocols and may be optimized in specific ways. One type does not use any protocol and is instead used to send and receive data to and from external devices.
## M_AXI
M_AXI is the port type which hosts the AXI4-Full protocol. This port may read or write to AXI slaves. An important constraint of this port is that it may only write 4 bytes (1 word) at a time. A good way to optimize a core which writes several different M_AXI addresses is to only write one at a time, such as if only 1 has changed. When declaring a M_AXI port, you should do it by creating a parameter with a data type shorter or equal to 4 bytes. You may then use a #pragma declaration to set it as a M_AXI type. The offset may either be set to a hex value or to off. By setting it to off, you can specify the base of the goal registers in Vivado just before compiling the bitstream. This is useful if the exact address of the target may change after compiling the M_AXI core. To edit the offset, double click the core in Vivado and change the offset value.
## S_AXILITE
S_AXILITE is able to provide input and output. The S_AXILITE port is made up of registers which are immediately accessible by the core, they do not go off somewhere to write. S_AXILITE serves two purposes in this project. The first is as a receiver of information. All of the thedata we send between IPs is received by an S_AXILITE port. This is due to the fact that it keeps  data from being corrupted. The secondary use it to display data which is to be read from Jupyter. Any IP that is mapped into the ZYNQ Processing System using the Address Editor may be accessed using Jupyter. The last use is a combination of the two. For tuning the Normalizer, we used the output from the RC Receiver’s M_AXI port that showed on the Normalizer’s S_AXILITE registers. These raw values were used to set the limits after some testing with maximizing and minimizing each channel.   

An important note, only one value may be written to the S_AXILITE port by the same core per cycle unless that core has an ARRAY_PARTITION pragma. Using an ARRAY_PARTITION allows each register to be individually referenced and written to. This is a good way to reduce the Interval.
## AP_NONE
The last port we will discuss is the AP_NONE port. This type is protocol-less. This means that it is essentially a group of bits which may be changed without any notification of this change. We use this port for talking directly to pins on external devices such as reading from the RC Receiver or writing the PWM to the ESCs. If you choose to use this port type, remember that the values may change many times within the same clock cycle. This means that if you reference a value from an AP_NONE port twice, the value may change.  

An important note, when reading from external pins, you may need to use a synchronizer. This device helps sharpen square waves by resolving the sloped edge into a sharp edge at a certain instant. We used a synchronizer before reading from the RC Receiver to resolve the input to a 0 or 1 from the in-between state it is at for a short time.
# Summary
* AP_NONE is used for reading and writing to external devices. It is volatile so should only be used for talking to external things.
* S_AXILITE is good for receiving data or presenting data in the core.
* M_AXI is the primary way to send data to other cores and to ask for data.

***
Written by Brennan Cain