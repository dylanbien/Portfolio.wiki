Monday- Monday I was tasked with getting the auto function working. In the auto function, as the start button is pressed, the ball takes a path around the entire contraption. While there was an initial code, that code contained many errors and it was easiest to start from scratch. In this code, I programmed the ball to go up the ramp, up the stairs, and then through the gate. The main issue I noticed was it often failed to turn on the stairs. After carefully searching the code, I realized it had something to do with the ramp.goHome(0) function. Because this function locks the code, it often skipped the turning on of the stairs. To fixed this issue, I moved around that staircaseTurnOn(On) function and ended up placing it at the start of the auto function. With this, the stairs were always running and issues no longer surfaced. The next issue I had was the opening and closing of the gate. Once the function was through, the GUI box dictating the movement of the gate got switched up. To alleviate this issue, I added a line of code at the bottom of auto that switched the location (open/closed) of the gate. Following this, the auto code worked perfectly. After careful trial and error, my hard work paid off with a working code that looped through all aspects of the perpetual motion device.

Tuesday- On this day I attempted to get the sensors working. Initially, the calls we were using were not even registering the sensors. To fix this, we wrote a code that went through and tested to status of all the IO pins on the board. Initially, they all came up false. We learned that this was the case because the initial 1 used in the getIO state function refers to section B (B = port 1). However, our boards were set up in such a way that they were sending power to section A (correlating to a port of 0). After this fix we began getting results. However, these results were not what we expected. First off we had been getting the IO state of pins 4 and 5 (relating to J4 and J5 on the board). The out was getting results from pins 0 and 1. Thus we realized that J4 equals port 0 and J5 equals port 1. Once we got the sensors connected to the code, the programming began. I created a KIVY button that when pressed ran a code that took the ball up the ramp when it sensed at the bottom and stopped when it sensed at the top. The largest issue was that it often missed the sensing on the top sensor. The code we created would go up a distance and then check the sensor. Often, the ball would leave the ramp while it was still moving and pass by the sensor when it wasn't sensing. I learned that the solution to this is a technique called threading. While I don't know exactly how it works, I am excited to learn about threading and pick up how to program it.


```python3

#inital calls used
ramp.getIOState(1,4)
ramp.getIOState(1,5)

#new calls 
ramp.getIOState(0,0)
ramp.getIOState(0,1)

```

Wednesday- I was absent this day due to an important Jewish holiday.

Thursday-Thursday I was gone for a high school water polo tournament in Orange County

Friday-Additionally, I was gone friday for day two of that tournament

**below is an image of the GUI used for the perpetual motion code

![Perpetual Motion Gui](https://github.com/dylanbien/Portfolio/wiki/images/IMG_8650.jpg)
