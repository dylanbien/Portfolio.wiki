Monday- There was no school Monday as it was President’s Day weekend.

Tuesday- After turning on the electronics last week, I began this week testing the motors. I began by opening a terminal and typing in python3. Once I had python open, I was able to import the necessary files and then search for ODrives. After finding them, I connected to their axises and initialized the motors. I messed around with the homing of the motors along with setting the velocity, max current, and position. Both of the radius ODrives on the sand table worked perfectly. The theta motor was, unfortunately, a different story. I was able to connect to it, but upon calibration, it would shake and then stop moving. Due to the inability to calibrate, it was unable to move at all. Calling on the expertise of blake, our ODrive master, we tried messing with the calibration current. When doing this, the entire system actually shut off...it seemed that the motor was pulling too much current from the power source. This can be a consequence of either a broken motor or broken ODrive hub. This is something I hope to look into in the coming days. 

Wednesday- We began the day by testing yesterday’s theory about the broken ODrive or motor. We plugged in a different motor into the existing ODrive hub and tested it out. It worked perfectly, making us believe that the current motor connected was broken. Before fully accepting this fact, we tried plugging in the potentially broken motor and removing the belt currently attached to it. To our surprise, the motor calibrated perfectly. This helped us determine that the while everything is working, the current power source was not able to provide enough current to get the motor to calibrate when it was attached to the main, center arm. Additionally, we believed that the current may have jumped up too quickly because the acceleration was too large. We replaced the current power supply with a larger one and hope to test it, and reduce the acceleration, tomorrow.

Thursday- Today we tested out this new, stronger power bank. After testing, with this new power bank, we were able to draw up “35” amps of current. This value is unique to the three wired motor and thus not precisely 35 (why I put it in parenthesis). We were able to get the motor turning, but after multiple uses it stopped working. We worried that this may have caused some sort of damage to the power bank (we need to do more testing in the future). To fix this issue, we ordered some larger, stronger batteries that we hope to arrive early next week. After this, we worked to the get the move_in_straight_line function tested. To do this, the code would take a staring point, ending point, and angle change, and print out an array of angles, radii, and radii change that would make a straight line. After, it would print out a graph with the corresponding radius and angle plotted.(Example of both in picture below). 


Friday


**Printed arrays used to form a triangle

![Constants image](https://github.com/dylanbien/Portfolio/wiki/images/feb18_1.jpeg)

**The triangle created from the arrays above

![Constants image](https://github.com/dylanbien/Portfolio/wiki/images/feb18_2.jpeg)