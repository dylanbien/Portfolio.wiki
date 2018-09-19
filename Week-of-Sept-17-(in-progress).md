Monday- Monday I was tasked with getting the auto function working. In the auto function, as the start button is pressed, the ball takes a path around the entire contraption. While there was an initial code, that code contained many errors and it was easiest to start from scratch. In this code, I programmed the ball to go up the ramp, up the stairs, and then through the gate. The main issue I noticed was it often failed to turn on the stairs. After carefully searching the code, I realized it had something to do with the ramp.goHome(0) function. Because this function locks the code, it often skipped the turning on of the stairs. To fixed this issue, I moved around that staircaseTurnOn(On) function and ended up placing it at the start of the auto function. With this, the stairs were always running and issues no longer surfaced. The next issue I had was the opening and closing of the gate. Once the function was through, the GUI box dictating the movement of the gate got switched up. To alleviate this issue, I added a line of code at the bottom of auto that switched the location (open/closed) of the gate. Following this, the auto code worked perfectly. After careful trial and error, my hard work paid off with a working code that looped through all aspects of the perpetual motion device.

Tuesday- On this day I attempted to get the sensors working. Initially, the calls we were using were not even registering the sensors. 


```python3

#inital calls used
ramp.getIOState(1,4)
ramp.getIOState(1,5)

#new calls 
ramp.getGPIOState(0,0)
ramp.getGPIOState(0,1)

```

Wednesday- I was absent this day due to an important Jewish holiday.

Thursday-

Friday-
