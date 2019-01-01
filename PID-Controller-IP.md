# Overview
As part of the hexacopter design, requirements for a PID IP were established to offset roll, yaw and pitch error factor when flying the copter. The proportional integral derivative control is a loop control mechanism, usually used for controlling industrial systems (See Figure 1). A PID controller continually calculates the error value as the difference between a set value and a variable measured during the process. The controller attempts to minimize the error over time by adjusting the control variable so that the position is determined by the following equation: 

![u(t) = K_p*e(t)+K_i*\int_0^t e(\tau)d\tau + K_d\frac{de(t)}{dt}](http://mathurl.com/y8s4g3mg)

Where Kp, Ki, and Kd are different from zero and denote coefficients for the proportional integral and derivative components (P, I and D). In this model: P takes into account the present error value and responds proportionally. For example, if the error is large and positive, the controlled output will be large and positive. I takes into account the past error values. For example, if the current output is not strong enough, the error will accumulate over time and the controller will respond by applying stronger action. D takes into account future error values based on the current rate of change.


# Interface
The PID controller takes in the normalized data from our sensors via the normalizer IP core as our measured values, as well as values from the controller receiver IP to set the target value, a delta time value based on the time delay between samples, and the Kp, Ki, and Kd constants for each value controlled (ex. thrust, roll, pitch, yaw).
The IP interacts with Jupyter Notebooks to simplify and speed up the changing of the constant values so we don’t need to recompile every time we tune / debug.
The IP outputs an RPY (roll, pitch, yaw) value which would be appropriate to reach out intended target value, which it passes on to the motor mixer IP. This IP will take the values and convert them to appropriate values for each of our six motors to thrust at.

# Function
Control is an important aspect that must be taken into account when aiming for stable flight. The PID controller is a simple and effective way we can try to stabilize our motor outputs and try to achieve a closed loop control system.
Using this IP core we try and stabilize our roll, pitch, and yaw during flight, the PID helps take into account proportional differences, accumulating errors, and tries to make sure we don’t over or undershoot our target values.
While tuning still needs some work, our IP core shows promise and is working as intended for the time being. We still need to strive to gain further control of the copter and achieve stable flight.
# Additional Notes
If you still need to understand how PID controllers work, there are plenty of resources online. There will be some of the ones we found quite useful listed in the references below. Also, while you are working with them, it may prove helpful to set 2 of the constants to zero when first starting off so you can see what each section of the PID adds to the overall stability of the drone. Depending on the state of the hexcopter when the REU program ends, there might still be some work left tuning the PID to get proper stability and control when flying.

# References
https://www.cds.caltech.edu/~murray/courses/cds101/fa02/caltech/astrom-ch6.pdf
https://www.csimn.com/CSI_pages/PIDforDummies.html
http://www.ni.com/white-paper/3782/en/

***
Written by Indira Avendano and Zain Merchant  
Modified by Brennan Cain