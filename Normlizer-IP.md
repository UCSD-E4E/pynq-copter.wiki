# Overview
This core is important for normlization. Normalizing is the process of converting a given number to be between 0 and 1. In our case, we keep all numbers bounded [0,1). The reason for this is the ap_fixed<16,1> allows [-1,1). We use normalized values throughout the project to prevent unexpected values from occuring in places that would lead to criticality.
# Interface
This IP takes a single ap_uint<6> that encodes the channels. Bit 0 is the status of channel 1 and so up the line.
The output of this IP is 6 channels of unsigned int (uint32_t). These results are passed along to a normalization core.
# Function
This core take 6 channels of unsigned intergers (uint32_t) along with a minimum and maximum, which are used to scale the values.
out=(in-minimum)/(maximum-minimum)
# Additional Notes
You can look at the s_axilite registers using jupyter to determine what the minimum and maximum should be. 
# Educator’s Note
This core, like the RC receiver, is a good start for students. There is one computation needed. Interval does not matter much here. For our implementation, we received an interval of 7. If you want to, you can provide some assumptions for students to make such as only one changing at a time if the input is that way. This could lower the interval to 1.
# References
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf
***
Written by Brennan Cain