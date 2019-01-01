# Overview
Given roll, pitch, thrust, and yaw how much power should go to each motor? The motor mixer gives a scaled output for each of those inputs. This is the core that converts from rpty to each individual motors output given a matrix for the mixing.
** This IP is now included within the PID IP core. We leave this core here as a simple core to practice modifying HLS code. **
# Interface
* This method takes 5 command signals in ap_fixed<16,1>. Index 0 is roll, 1 is pitch, 2 is thrust, 3 is yaw, and 4 is kill.
* Rpty should be bound [0,1) and kill is passed through regardless of value.
* The kill channel is passed through to the sixth index of the output.
* The outputs to this method are 6 channels fo ap_fixed<16,1> that are bounded [0,1).
# Function
* Converts the 4 channels of input to 6 channels of output using a 3 by 6 matrix involving rpy and thrust as a scalar.
* Passes kill through from input index 4 to output index 6.
# Additional Notes
* The mix matrix can be found using online mixers or by taking the distance from each motor to the axis of rotation. This would be use the length of the arm and the angle from the axis.
* **ENSURE THE KILL SWITCH PASSES THROUGH**
# Educators Note
When teaching mixing, there are many ways to do it. I present one way but others include thrust as a multiplicative scalar. The main goal is that the students figure a way out that works for them and gives reasonable results. You can enforce that the mixer remains responsive at high thrusts and low thrusts or you may let it become less responsive at these extremes.
# References
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf
***
Written by Brennan Cain