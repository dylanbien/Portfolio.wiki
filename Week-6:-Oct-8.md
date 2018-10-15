Monday- I arrived on Monday with the goal of finishing up connecting the tablet to my RaspberryPi. First, I manually changed the IP address of the PI to 172.12.21.2. By giving all the PIs the same IP address, tablets can be connected to any pi and interface with all of them. Following, I had to install a few packages which allowed the PI to interface with the tablets. I installed using the command line: sudo apt-get install realvnc-vnc-server realvnc-vnc-viewer. This command downloaded a number of things and took about 5-10 minutes to complete. After, I went back to the tablet and changed a few last minute settings. I hardcoded this new IP address and set the login username as PI. Once this was done, I attempted to interface with the Pi and it worked! At this point, it was time to try running a code. I opened the flappy bird code and set it up to connect with the Pi. It ran, but only on a monitor, not the mirror on the tablet. My partner and I worked to solve this issue by changing a variety of settings on both the Pi and the tablet but had no such luck.

Tuesday- For a number of reasons I was only in Engineering for 30 minutes today. In those 30 minutes, however, I got much done. In regards to yesterdays issue, someone figured we needed to enable the direct capture mode, a change I made immediately. The flappy bird code worked perfectly so I attempted to get some of our other project examples working. After setting it up and running it, the GUI seemed to be messed up. The buttons seemed to respond when seemingly random parts of the screen were clicked. I figured out that the GUI was perfectly flipped across the center-horizontal axis. This is an issue with the Kivy and one I was working to fix until class ended.


Wednesday- Wednesday there was no Engineering due to the PreSat and Senior Activities.

Thursday- Thursday I was assigned with editing and commenting on the Stepper.py code, a class used to run stepper motors. First I reviewed the init function. I added comments on how to use it and adjusted the location of the parameters so they are in their correct spots. Following, I added a necessary line {self.setMicroSteps(micro_steps)} so when people change the micro steps it actually changes in the motor. I continued to add comments on the functions and added some single line functions to change the acceleration and deceleration. I added directions on how to use certain functions and what values could go in the parameters (ex- setting direction takes a boolean: 0/1). Finally, I added some comments of functions in motor.py that users may want to take advantage of. Overall, this activity helped me become much more familiar with the stepper.py and motor.py classes. I feel much more comfortable using them and feel I can do so in the most efficient and effective way possible. I am excited to test out my edits on Monday and I am hopeful that they work.

Friday- I was gone Friday due to a water polo trip. I left to the east coast- Johns Hopkins University- on a recruiting trip to meet the team and check out the school. 


**An image of my edits overlapped with the initial stepper.py

-Green is added

-Red is deleted

![Stepper.py](https://github.com/dylanbien/Portfolio/wiki/images/oct_8_1.png)