# Overview
Any unmanned aerial system (UAS) needs a radio controller of some type. In our specific case, we used a FRSky OpenTX controller and receiver. You are free to use whatever system you would like, but we made certain assumptions because of this system. For hooking this into the board, we used the seperated channels and took channels 1-6 into the analog ports of the shield.
# Interface
This IP takes a single ap_uint<6> that encodes the channels. Bit 0 is the status of channel 1 and so up the line.
The output of this IP is 6 channels of unsigned int (uint32_t). These results are passed along to a normalization core.
# Function
This core takes the six input channels and counts the number of ticks that each channel is high per cycle. It passes these accumulator values on to a normalization core which should scale these values to the minimum and maximum to be expected.
# Additional Notes
Before arriving at this core, the inputs from the RC should go through a synchronizer to ensure they are clean. If you do not synchronize the results, the inputs from the RC may not form a true square wave.
It is very important that this has an interval of 1. Any higher and you may miss important rising or falling edges.
Ensure teh RC Radio matches FLU conventions for corrections. Positive yaw is CCW, positive roll is to the right, positive pitch is forward.
# Educator’s Note
This core is a simple start for students. It introduces ap_none as an interface as well as m_axi. The only computation required is to keep a running accumulator of the time each channel remains high.
## Additional References
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf
***
Written by Brennan Cain
