Monday- Monday I arrived with high hopes and excitement to get my device working. Having determined last week that there was an issue with the hardware, my partner and I decide to comb through every piece of equipment extremely carefully. We began by taking everything apart and disconnecting all the wires. From there, we used the voltmeter to test the power supply and all the wires we were using. Everything was working as expected and receiving the desired 24 volts. Following, due to a malfunction, we had to switch out our entire hardware. We took our previous system that had successfully run our perpetual motion device. We got it hooked up and everything began to work perfectly. Debugging our code, we had to change curtains ports and PWM values, but we finally got the individual code working. Next, we began working on the start code. We started by determining what distances our towers were at and changed the preset universal variables. Following, we changed the code to follow a certain path. It seemed however, no matter where the ball was, it followed the same path. This made us think a sensor was broken. We wrote a code that outputted the sensors values, and as expected one of them was not working. Class ended just as we were about to swap it out.

Tuesday- Tuesday was an extremely successful day. My partner and I began the day by switching out the broken sensor we had identified on Monday. We tested all the functions with this new sensor and they worked perfectly. At this point, we began cleaning up the auto code. We noticed that the arm would sometimes miss the desired position. To fix this, we created a loop that would run the dropping and picking up actions multiple times. Additionally, we raised the sensors so that they would always sense the ball (they were too low and would sometimes miss it). Following, my partner and I did some work on the Kivy. We notice that when the button was pressed it didn’t change color even through we wanted it to. To alleviate this issue, we tried using helper function and creating new events. While we didn’t get this problem fixed, my partner and I will continue to work on it in the future.

```python3
#a loop created that would attempt to pick up a ball multiple times if necessary

while (self.isBallOnTallTower() and i <=3) :
                self.pickUpBall()
                i += 1
                sleep(1.5)
            
            if (not self.isBallOnTallTower() ) :
                sleep(.5)
                self.setArmPosition(lowerTowerPosition)
                sleep(2)
                self.dropBall('tall')
                sleep(.5)

```
