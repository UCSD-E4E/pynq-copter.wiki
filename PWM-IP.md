# Overview
Pulse-Width Modulation (PWM) is used by many types of embedded systems to communicate, especially Electronic Speed Controllers (ESCs). In PYNQcopter, the PWM IP is used to convert from arbitrary precision fixed point values to the PWM signals which may be interpreted by the Opto 15A ESCs on the Flamewheel F550. 
# Interface
* This IP takes 6 ap_fixed<16,1> values between 0 and 1 from axilite. These values are compared against calibrated minimum and maximum time high values to create a scaled duty cycle. 
* Three ap_uint<16> values are also taken from s_axilite: min_high, max_high, period.
    * Min_high is found by connecting the board to an oscilliscope and setting the ap_fixed<16,1> value of the correspondnig motor to 0. Then, search to find the value for which the falling edge is exactly at 1120ns, or whatever the minimum value for your specific ESC is.
    * Max_high is found by connecting the board to an oscilliscope and setting the ap_fixed<16,1> value of the correspondnig motor to 1. Then, search to find the value for which the falling edge is exactly at 1920ns, or whatever the maximum value for your specific ESC is.
    * Period is found by connecting the board to an oscilliscope and setting the ap_uint<16,1> value of the correspondnig motor to any value. Then, search to find the value for which the rising edges are offset exactly at 2500ns, or whatever the minimum period value for your specific ESC is.
* The output from this core is a single ap_uint<6> over ap_none interface. This allows the output to be treated as raw pins which can be connected to the external pins of the PYNQ board using the wire distributor and a concat block. The bits of the value represent whether the external pins going to the ESCs will be high or low, with the zeroth bit being the zeroth motor.

# Function
* As you may guess, this core converts normalized ap_fixed<16,1> values for each motor to PWM signals using the calibrated parameters if the min and max high time as well as the period length. 
* This function holds an accumulator value which is incremented each clock cycle. This accumulator is compared to the min_high, max_high, and period values. 
* For each bit in output where “acc” is the accumulator and “in” is the input value scaled to the duty range: bit=((acc<min_duty)|((acc<in)&bit))&(acc<max_duty)
* If the sixth motor input is greater than .33 (arbitrary value) kill all motors. This acts as a kill switch for safety. This value will be passed from the RC receiver to here to ensure safety.
# Additional Notes
* For searching for the values, I specify a very high number and use a binary search to find the correct value. You may also use a proportion of your output to the goal output and use that scalar to find a close goal value.
* The sixth motor value is in m[6]. This is not an actual motor, just the encoding used to pass it along. Placing the kill condition in the RC and passing a bool to this IP is also possible.
* An important part of this core is that the interval given by the report after synthesis is 1. This means that new data can enter every clock cycle.
* Be sure that there may not be a second rising edge before the end of the period. This will lead to unexpected results from the motors at flight time. Causes include the inputs increasing midway through a cycle and conditionals around the time of min_high.
# Educators Note
* Ensure your students DO NOT connect th PYNQ board to the ESCs of the motor until they have finely tuned their constants. Only supply them with oscilliscopes at first for safety.
* For checking that the PWM core works with their ESCs, remove the propellers from the motors before testing and only run for a short time. Long times with no load cna damage brushless motors.
* If you wish to, you may supply the interface, and expected output. Be sure to warn them of the possibility of rouge values and let them think about how to handle values out of range
* Triple check that the kill switch is functional before flying.
# References
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf
***
Written by Brennan Cain