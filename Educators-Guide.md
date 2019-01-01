# Overview
This document is intended for educators and will explain how to best cater to students who are learning controls or about HLS.
# Teaching HLS and FPGA
As explained in the other sections of documentation. This project seeks to provide educators, mainly within the realm of FPGA development and HLS with tools to help their student build a physical, working project. 
The project was set up in such a way that it should be easy to supply the students with certain portions at a time to implement. This method, called black boxing, allows the students to program to match the interface without the need of knowing the underlying structure of the rest of the code.  When assigning these parts, You may either supply them with the skeleton interface (method declarations) or just with a concept interface such as 32-bit fixed point with 3 integers over s_axilite. 
To begin your instruction, we would recommend first creating example IP cores through the tutorials at http://www.fpgadeveloper.com/2018/03/create-a-custom-pynq-overlay-for-pynq-z1.html. This tutorial teaches how to create and compile a very simple IP core, as well as how to push it onto the PYNQ board. This tutorial, in conjunction with the information in “Getting Started with the Pynq-copter repository” in our documentation, will give you and your students all the knowledge they will need to develop on this platform.
# Teaching Controls

***
Written by Brennan Cain