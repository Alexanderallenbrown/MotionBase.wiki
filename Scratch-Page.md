##Awesome Websites for Reference##

#####This one talks about a controller used for 6DOF###

[AMC1280USB](http://motionsim.blogspot.com/p/projects.html)

#####Here's one that's a whole forum of people wanting to build. Good info on motors and shtuff.###

[Motion Forum](http://motionsim.freeforums.net/)

[Motor choosing](http://motionsim.freeforums.net/thread/21/choosing-motors)

[That guy's motors](http://www.automationdirect.com/adc/Shopping/Catalog/Motors/AC_Motors_-_General_Purpose_and_Inverter_Duty_(0.25_-_300HP)/AC_Motors-General_Purpose,_Rolled_Steel,_IronHorse_(0.33_-_2HP)/3-Phase_Motors,_56C_(0.33_-_2HP)/MTR-P75-3BD18)

[That guy's inverters](https://www.driveswarehouse.com/p-2525-wj200-007sf.aspx)

[Thanos's Gearbox](http://www.automationdirect.com/adc/Shopping/Catalog/Power_Transmission_(Mechanical)/Aluminum_Worm_Gearboxes_(Speed_Reducers)/WGA-50M-080-H1)

## Getting motor angles from leg lengths

Andy has a pretty good function for this, but it makes some assumptions that aren't great. We need to be able to say, for a given leg length on the motion platform, what angle the motor will need to go to. We cannot assume that the motor arm and the connecting rod (going to the platform) are always in-plane. The setup might look something like this:

![motor](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/master/figures/motor_angles.png)

By the way, I (aab) made the above figure in Inkscape, stored it in the figures/ directory of the repository, and then pushed. Now, I can just link to a picture on our own repository instead of using Imgur. Anyway, here's the deal.

* we know that the lengths of the connecting rod and motor are constant
* we can calculate the distance between O and P (the leg lengths from Andy's file)
* we can calculate the position of Q (the connection between the motor arm and the connecting rod) in 3D space for a given angle

Using this, let's find out how to calculate that angle! Given a vector r(p/o), and knowing |r(q/o)| and |r(p/q|, can we find an angle theta between 0 and 90 degrees that satisfies the kinematic chain?

See this for some ideas: [here](https://github.com/ThomasKNR/RotaryStewartPlatform/blob/master/src_arduino_code/platform.ino)

**hint**: you can't do this in closed form. You'll have to use some sort of "optimizer" to calculate the length of the vector between the motor arm and the platform for each motor, and decide whether to make the motor angle larger or smaller based on the difference between the connecting rod length and this distance. The link above uses this algorithm in the get_Alpha() function. I (AAB) can help with this if needed... I spent much of this evening writing this algorithm up in Python, and it works, but I want you guys to give it a shot on your own.

## Arduino Interrupts in PWM Code
Interrupts activate when there is a change in signal A or B from the encoder. When a change is detected, the interrupt function runs once, then the Arduino resumes looping where it left off. B is 90 degrees out of phase so if A just went HIGH and B is HIGH, we are moving forward; if A just went HIGH and B is LOW we are moving backward. The encoder count is increased or decreased by one count (according to the change) within the interrupt function. Within the loop the interrupts are turned off, the count is set to the current value, then interrupts are turned back on. This method ensures that the count value being operated on by the loop cannot change mid-loop.

## Changing Mini-Platform Code to use PWM
equation for PWM (us) to motor angle (rad): us = (zero(i) - theta(i))*servo_multiplier