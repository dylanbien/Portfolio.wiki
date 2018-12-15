Monday-  I was sick Monday and thus not at school.

Tuesday- Tuesday I continued working on an interface I created to test out a Delta Arm. I mapped out how I was going to create the interface and what information I would need in order to best create a Delta Arm. First, I created a grid layout which would ask individuals the various characteristics of each motor (port, angle, zero_steps, ninety_steps) and then the characteristics of the delta arm (arm lengths and triangle lengths). Following, the code would take this information and create a Delta Arm from it. From there, the user would be able to go to different angles or steps or move in a Cartesian plane. In the future, I hope to figure out how best to create a delta arm and shift away from inputting too many variables into the Delta Arm constructor. The main issue I had today was getting the text from a box, but I learned I can fix this issue by creating object properties for each text input and I hope to do so in the coming days!

Wednesday- After doing some research at home, I figured the best way to store the data for a delta arm is through a named tuple. In doing so, I can assign values with a corresponding name. I added this to the code and got the input values on the screen to populate with saved values. After going to set up the arm, I learned that unfortunately, one can’t change values in a named tuple. For this reason, a different way to store data would need to be used. I ended up just creating a new class which houses this information. I got this code written and it now works correctly. In the future, I hope to begin setting up the testing page so that once users create an arm, they can easily test and move it around.

```python 3
#The class I created to house the data for each Motor
class MotorData:
    def __init__(self, port, angle, zero_value, ninety_value):
        self.port = port
        self.angle = angle
        self.zero_value = zero_value
        self.ninety_value = ninety_value
```

Thursday- Thursday I worked on cleaning up and commenting on my final Delta Arm code! I began by opening the two different versions of Delta Arm that had been used in the past. I picked and choose the most relevant and cleaned up function, adding a release, is_busy, and move_all_different_position_steps to the current code I had been using. Following, I added a number of headers to the code, including those for the init function, steps functions, angle functions, and kinematic functions. After that, I did some testing to ensure that the code I wrote was working perfectly. I created an arm through the new named tuple method and it worked perfectly! Additionally, I helped finalize and review move to point in a straight line, a code which we got working near the end of class. Overall, I am excited to see how my new and improved Delta Arm gets used on existing and future projects.