Monday- Monday I arrived with high hopes and excitement to get my device working. Having determined last week that there was an issue with the hardware, my partner and I decided to comb through every piece of equipment extremely carefully. We began by taking everything apart and disconnecting all the wires. From there, we used the voltmeter to test the power supply and all the wires we were using. Everything was working as expected and receiving the desired 24 volts. Following, due to a malfunction, we had to switch out our entire hardware. We took our previous system that had successfully run our perpetual motion device. We got it hooked up and everything began to work perfectly. Debugging our code, we had to change curtains ports and PWM values, but we finally got the individual code working. Next, we began working on the start code. We started by determining what distances our towers were at and changed the pre-set universal variables. Following, we changed the code to follow a certain path. It seemed, however, no matter where the ball was, it followed the same path. This made us think a sensor was broken. We wrote a code that outputted the sensors values, and as expected one of them was not working. Class ended just as we were about to swap it out.

Tuesday- Tuesday an extremely successful day. My partner and I began the day by switching out the broken sensor we had identified on Monday. We tested all the functions with this new sensor and they worked perfectly. At this point, we began cleaning up the auto code. We noticed that the arm would sometimes miss the desired position. To fix this, we created a loop that would run the dropping and picking up actions multiple times. Additionally, we raised the sensors so that they would always sense the ball (they were too low and would sometimes miss it). Following, my partner and I did some work on the Kivy. We notice that when the button was pressed it didn’t change color even though we wanted it to. To alleviate this issue, we tried using helper function and creating new events. While we didn’t get this problem fixed, my partner and I will continue to work on it in the future.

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

Wednesday- Wednesday I arrived with a new task assigned: set up a new system with which all computer programmers in the academy will use. One of the biggest issues we have had is an inability to easily debug code. This is because there are no extremely useful IDEs that can be used on the Raspberry Pi. To alleviate this, the teacher created an image that could be put on tablets that would be able to run and connect to our Raspberry Pis. First, I would plug the tablet into the new image and set up the reboot system. I would select the new image and download its information onto the tablet. The download would take about 15 minutes; following, I would rename the tablet and plug it in to charge. While the image was downloading, my partner and I went around the DPEA looking for more tablets and accessories. We went into the storage above and crawled through and underneath the arcade games. We came up with 18 tablets, 18 chargers, and about 8 keyboards.

Thursday- Once all the devices had been set up, I had to assign them to all the individual students. Labels had been printed up of everyone's name and I had to place them on their specific devices and objects. I placed labels on the tablets, extension ports, and chargers. After finishing that and ensuring that everyone had all 3 pieces of equipment, the bell rang and the class ended.

Friday- Once all the devices were set up, it was time to begin getting used to and using them. After acquiring my own device and connecting all the ports, I began connecting the required apps. The first one was a terminal called GitKraken. This is an extended version of the basic terminal but has much more functionality. I am able to view all the different branches at once and seamlessly switch between them. I can also commit, add, and push simply. Following, I set up PyCharm, an IDE (integrated development environment). As mentioned in previous days, the main purpose of this is to have the ability to debug our code. After, I attempted to connect a RaspberryPi to my tablet. In order to do this, I had to change the static IP address of my device. I was in the middle of doing this when I had to leave early for a water polo tournament in Palos Verdes.

**a snapshot of the new IDE Pycharm's icon that I will be using


![Robotic Arm](https://github.com/dylanbien/Portfolio/wiki/images/oct1_1.jpeg)