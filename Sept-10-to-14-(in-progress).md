Monday- The first day of the week was filled with a variety of tasks. I began the day working on hardware. Following the GitHub readme file, my group and I were tasked with setting up the wires to the perpetual motion project example. The largest difficulty we faced was figuring out how to power some of the sensors. The power, group, and sensor ports were not obvious and so we had to do some trial and error to get it working. Following, I worked on cleaning up the last of the circuit boards. I used the fancy solder again to clean the individual tabs on the board. The largest issue I faced was melting one of the wire ports. The counter this, I used pliers to bend the pins far away and not heat up the plastic covering of the wire ports. 

Tuesday- Tuesday consisted of an organizational day. I began the day by finishing up the wiring for a number of the perpetual motion and robotic arm consoles. From there, I worked with a group to document the wiring so it is accessible and verifiable by other students and mentors. Following, I worked on the code for the perpetual motion console. The largest issue was the fact that the code would freeze. This required restarting the RaspberryPi and eliminated any chance of looking over error messages. To combat this, my group figured out what buttons would crash it, and avoid pressing them. Overall, I was successful in getting the stairs, run by a single motor, turning. We couldn't adjust the speed, but getting it moving is the first step. In addition, we got the stepper motor running, still not able to control it, and the sensors set up and with power. I had success throughout the day getting the hardware and basic code running, but still need to edit and adjust the complex, in-depth code.


Wednesday- I spent the beginning of the day reviewing and ensuring the hardware was correct. This included sending power to a few terminals that didn't have them, including the sensors. I also switched out a few boards and servos that were not working. Following, I got with my partner and went through the Perpetual Motion code line by line. The initial errors we saw were from the ramp object, of the stepper class. Looking through the stepper class, I noticed a funny thing. The class was written in camel case (goHome), yet it extends a class called motor.py, that uses underscores (go_home). The code was all confused and was not running the ramp. To fix this, I created helper functions that were named with underscored and called a camel case function. Once I got this running, I began reviewing the main.py code that was related to the ramp. I was becoming familiar with the code, just as the period ended.

ex of helper code:

def go_home(self):

    self.goHome()


Thursday-


Thurs- get ramp working/ init