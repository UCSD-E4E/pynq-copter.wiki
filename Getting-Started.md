# OVERVIEW 
This document will help guide you through the Pynq-copter repository, as well as go through the process of synthesizing the HLS IP cores, creating a block design with the IP core, synthesizing the block design to generate a bitstream, and finally, downloading the bitstream as an overlay on the Pynq-Z1 board using Jupyter Notebooks using the Pynq-copter repository. 
Keep in mind this guide is based off a Linux operating system.
**For downloading instructions, refer to the “Download dependencies” document in the PYNQ-HLS tutorials: https://github.com/drichmond/PYNQ-HLS/blob/master/tutorial/notebooks/io/2-Creating-A-Vivado-HLS-Core.ipynb

# Repository
This pynq-copter repository has two primary folders: 
The “pynqcopter” folder directory contains the generated bitstreams of a completed block design, or “overlays”, that can be flashed onto the PYNQ-Z1 board. It also contains an “IP” folder directory containing synthesized HLS IP Cores added to the Vivado IP library for easy access and integration into a Vivado block design. 
The “notebooks” folder directory contains .ipynb files, or Jupyter Notebooks, that are used in Jupyter Notebooks to activate and interact with the overlays on the Pynq-Z1 board. 

# Prerequisites
This tutorial as well as all other parts of this project require the Vivado Design Suite v2017.4. This includes the HLx application, as well as the HLS application. Before proceeding further, ensure Vivado is installed on your machine and you have sourced it into your environment.
Creating and Synthesizing an HLS Core using the Pynq-copter Repository
To get started, clone or download the pynq-copter repository. (using whatever means most comfortable to you, the user) 
Under the “pynqcopter” folder, go into the “ip” folder. This folder contains all the HLS IP cores synthesized for this project. To create your own HLS IP Core, create a copy of the “mixer” HLS IP Core folder we have provided. 
The “mixer” folder contains: 
An additional “mixer” folder - This will only show if you have already built the mixer IP. If you have not yet built the IP, this folder will not exist.
A “mixer.cpp” file - This is the source file where you will write the primary code for the core, essentially the core’s function. **Compiling this will generate a synthesis report that reports information on the latency of the HLS ip core, the types and amount of hardware used, etc.
A “mixer.hpp” file – This is a header file where you can declare and initialize variables or external functions used in the core. 
A “main.cpp” file – This is a testbench file where you can write code to test your source code for the HLS core. This file allows you to simulate the HLS core on an FPGA board. This template uses the xc7z020clg400-1 target board.
A “_init_.py” file 
A “mixer.py” file 
A “makefile” 
Once you have made a copy of the mixer folder within the same directory, rename it to whatever you would like your custom HLS IP core to be called. 
If you haven’t already, delete the “mixer” folder inside your newly renamed IP core folder. Next, rename all “mixer” files to whatever you renamed the “mixer” folder as. 
Now that you have deleted and renamed the necessary files, there are minor modifications you will need to make to each of the files under “yournewip” folder. Anything referred to as “ctrlloop” in any of the files should be renamed to “yournewip” name. The following is a detailed list of lines in the specific files you will most likely need to change.
“_init_.py” 
Change “from .mixer import Mixer” to “from newip import NewIp”
“newip.py”
On line 38, change “class Mixer(HlsCore):” to “class NewIp(HlsCore):”, or whatever you wrote for “import” in the “_init_.py” file
On line 53, change “bindto = ['UCSD:hlsip:mixer:1.0']” to “bindto = ['UCSD:hlsip:newip:1.0']”, or whatever you renamed your HLS ip core.
“newip.cpp”
Make sure your top function is the same as whatever you renamed the custom HLS IP core. In this case the top function on line 55 would be changed from “void mixer()” to “void newip()”
Remember to change the include in line 35 to “newip.hpp”
“newip.cpp”
In line 35 and 36, change “ifndef” and “#define” to “_NEWIP_HPP”
In line 81, change the function reference from “void mixer()” to “void newip()”
“main.cpp”
Line 35 change “mixer.hpp” to “newip.cpp”
Remember, some of these minor changes are dependent on how you decide to set up your code/program. 
Once these minor modifications are made, you can easily modify the body of the source code “yournewip.cpp” function to what you would like your custom IP to do, as well as the body the testbench, or “main.cpp” file, to appropriately test/simulate your HLS Ip core. 
To modify and resynthesize existing IP cores we created, all the minor modifications have already been made for you, so you can immediately start modifying the body of the source code to your needs. 
 After you have completed all your modifications to the IP core files, you can easily synthesize your changes by opening the HLS IP Core folder directory in a Linux terminal and running “make”. 
Once you’re IP core source code has successfully synthesized and simulated, you should see the following on your terminal: 
Your IP core has now generated an “RTL” that will be exported as a Vivado IP to the Vivado IP library repository, which will allow you to easily integrate your custom HLS IP core to the block design you will create in Vivado. To ensure your HLS IP has successfully synthesized, simulated, and exported, you will see a new folder under the “yournewip” folder directory called “yournewip”. This folder allows you to open your IP core in Vivado HLS. To open, modify, and synthesize your IP core code in Vivado HLS instead of through Text Editor and the terminal, run the command: `vivado_hls`. This opens the HLS IDE and allows you to create a project and add the files. You wan to “Create new Project” and give it a name. Next you will add the <IP_NAME>.cpp and <IP_NAME>.hpp files to the project and set the top function to <IP_NAME>.  Next, you will add the main.cpp as a testbench file. Next, you will select the xc7z020clg400-1 board. When you click “Finish”, your project will be created. To synthesize the IP core, you can click the green run button at the top of the editing frame.
# Creating a Vivado Block Design and Generating a Bitstream
Now that you have exported the HLS core as a Vivado IP, you can create and synthesize a block design with the custom HLS IP core you created to generate a bitstream. This generated bitstream can then be imported onto the PYNQ board as an overlay. 
To begin, we have provided a template overlay under the “hex” folder to easily modify and integrate your HLS IP core. 
Make a copy of the “hex” overlay template inside the same directory and rename it to whatever you want your overlay to be called. For explanation purposes, we will rename our copy as “yourNewOverlay”. 
Inside your newly renamed yourNewOverlay folder directory, open a terminal and run the following command to open the hex overlay template in Vivado. 
(insert command)
Once Vivado opens with the hex template, under the Sources tab, click on the “hex_wrapper” drop down. Next, select “hex.tb”. This will open a new tab with a template block design.
Click on the “hex_0” IP core block and delete it. To add your custom IP core, click on the “+” sign and search for your custom IP name. In our case, we search for “YourNewIp”. Once you have found the IP you previously created and synthesized in Vivado HLS, select it and press enter to add it to the block design. 
Wire up your HLS IP to your needs. Refer to (wiring or similar documentation) to help with wiring a block design with your IP core. **Go more in depth?
Once all the components you need are properly wired up, go to the “Address Editor” tab
In the Address Editor you will need to make sure the appropriate IP Cores have an offset address. Do this by clicking the respective cell for your HLS core, and any other IP cores that are connected or mapped together in the block design. 
Additionally, ensure you have “Mapped Segment” and “Included Segment”. You can do this by right clicking on the cell for the component you need to map and include to a master component. 
Once you have completed modifying the block design, validate the block design by selecting the Tools tab. Form the tools drop-down select “Validate Design”, and wait for Vivado to confirm your design. If there is an error occurs, a Critical Warning tab will pop up. 
If validated, you can now export the block design to yourNewOverlay folder directory. Under “File” dropdown, go to Export and click on export block design. This will open a tab that will generate and export a .tcl script that can be used to recreate this block design. For tcl file, modify the directory of the tcl to the following. (be more clear)
(insert image)
Make sure to unselect “Automatically create top design”. Press OK, and exit Vivado. 
You will now see a new .tcl file under your overlay folder directory. Just like when your created your HLS core, you will need to rename every file formerly named “hex” to “myNewOverlay”. Additionally, you will need to modify any former reference to “hex” in the following files to “myNewOverlay”.
Once your new custom overlay folder directory looks like this:
You are now ready to synthesize the block design and generate a bitstream to implement as an overlay on the PYNQ board.
Open the folder directory in a terminal and run “make”. It will take between 15-20 minutes to successfully generate a bitstream. Once your terminal shows the following, your bitstream has successfully generated.
You are now ready to download the pynq-copter folder onto the board.
Downloading the pynq-copter folder onto the PYNQ-Z1 board
Now that you have generated the bitstreams for the custom IP core you want to interact with, you need to download the updated pynq-copter folder onto the PYNQ board.

First, make a copy of the pynq-copter folder.
If your PYNQ-board is properly connected and turned ON to your computer network, go to your Network folder and type in:
(go to pynq board network)
Here you will see all the folders and files currently installed/downloaded on your PYNQ board.
(Show visual example)
Paste your updated pynq-copter folder here. This move will take about 5 to 10 minutes to completely download onto the PYNQ board.
Once the pynq-copter is fully downloaded onto the PYNQ board, open your preferred internet browser and search for “192.168.2.99”. This will open Jupyter Notebooks as described in the previously referenced “Getting Started with PYNQ” documentation. 
Open a terminal on Jupyter Notebooks. To access the overlays on the pynqcopter folder downloaded onto your board, write the following command: 
sudo -H pip3.6 install --upgrade ./pynq-copter
Once this command completes processing, a folder title “Pynqcopter” will appear in your home folder directory in Jupyter Notebooks.
Remember, if you make any future updates to your local copy of the pynq-copter repository, and have already gone through the process of downloaded the pynq-copter repository to your folder at least once, you do not need to copy and paste your entire modified pynq-copter folder to the PYNQ board again. After downloading the pynq-copter folder once, you can simply copy and paste new or modified folders you have updated within your local pynq-copter folder, to the pynq-copter folder you originally downloaded to the PYNQ-Z1 board. 
# Additional Notes

***
Written by Indira Avendano  
Modified by Brennan Cain