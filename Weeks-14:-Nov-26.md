Monday- I began Monday with working on getting the server up and running. In order to do this, I had to figure out what kind of information I wanted sent back and forth. First, I decided types 0x1 and 0x2 were set up so a ping and pong could be sent back and forth and ensure that the server was set up. From there, 0x3 was used to set the difficulty, 0x4 to move forwards or backward, and 0x5 to turn left or right. When run, a single digit will be sent which will represent a specific command. For the difficulty, 0 = easy, 1 = medium, and 2 = hard. Additionally, for moving, 0 will mean forward and 1 will mean backward and for turning 0 will mean left and 1 will mean right. After setting that up, I wanted to make sure that the penguin could move on the display. I walked through the code, fixing any issues that arose and got the penguin moving and turning in all directions. I set up a test code which I was in the middle of running when class ended. In the future, I hope to get the display fully tested and then begin moving the penguin with commands from the server.

Tuesday- Tuesday I worked mainly on testing the movement of the penguin. I began by getting the movement of the penguin connected to the keyboard. I looked online to find out how to connect the two. In order to do so, I had to create an initialization function which created a keyboard and binded its keys to the code. From there, I created a function which identified a key when it is pressed down. If the key is down it moves down, left it turns left, right it turns right, and up it moves up. From there, I set up print statements which state if the penguin is going to hit an obstacle, a wall, or gets the fish and wins. After getting this done, I now want to work on the delta arm and get it moving in a Cartesian plane.

Wednesday- On Wednesday I worked to get the delta arm moving in the Cartesian plane. When I ran the prewritten code, the arm would randomly move. I realized that I had no idea where the origin of the plane is located. In order to figure this up, I set up a number of print statements within the functions and static functions. I created a map of what happens when the move_in_a_straight_line() function is called. It runs a number of functions which transfer to a Cartesian plane, flip to a YZ plane, and turns it into angles. In all location, I added statements which say when it starts when it ends, and what it is returning. From there, I ran the code with values (0,0,0) and was presented with the angle 71 for all. Class ended, but I hope to continue working on the arm and get it successfully working in the XYZ plane.

Thursday- Thursday I continued working to get the delta arm moving in the Cartesian plane. The first thing I did was analyze the 71-degree angle that was presented when (0,0,0) was put into the designated code. While this value seemed correct, the correlating position value was wildly off. A 90-degree angle is at position around -40, but when changed from angle to position it gives a position of 50,000. The first issue was that when we changed from running a normal motor to a stepper motor, we didn't fully adjust for the multiple of micro steps. We fixed this issue and the get_position() function now works as intended. However, when we run the angle to position function we still received the same value. This function uses two numbers in its calculations in addition to the angle it is given. It uses zero_values, which equals -2000, and ninety_values, which equals 64000. In the future, I want to try dividing each of these values by the micro steps value or divide a single, final answer by the micro steps value. 

Friday- After speaking with the individual who wrote delta arm, and analyzing the code which transfers from an angle to a position, I learned that array zero_values takes the number of steps necessary to make each motor horizontal, and ninety_values takes the number of steps necessary to make the arm vertical. Realizing that these values were unique for each delta arm, my group began figuring out what these values are for each motor. In order to do so, we took the bottom part of the arm off and tested different positions. We learned that each motor takes approximately 6 steps to go horizontal and 106 to go vertical. We began testing out our coordinate system and were excited to see the arm moving successfully in a Cartesian plane. The only issue we noticed was that when an arm moved in the X and Y direction, it would move slightly in the Z direction. We believe this may be a slight rounding error and hope to investigate in the coming week. Additionally, we hope to get the server set up to send data and move the arm.

#A brief code I wrote to test a range of functions on the delta arm
```python3 

from time import sleep
import DeltaArm

arm = DeltaArm.DeltaArm(0,1,2)
arm.home_all()
print("Sleep")
sleep(5)
print("Done homing")

arm.compute_triple_inverse_kinematics(0,0, 0)
sleep(1)

arm.position_to_angle(0,-50)
arm.angle_to_position(0,25)
print('ready')
arm.move_to_point(0,0,5)
print('at 0,0,5')
sleep(4)
print('going')
for i in [x*.4 for x in range(0,12)]:
    arm.move_to_point(i,0,5)
    sleep(2)
    print(i)
```


**The basics of how the code transfers cartesian to angles (3 sphere are used)
![Test code](https://github.com/dylanbien/Portfolio/wiki/images/Nov_23.png)