##Awesome Websites for Reference##

#####This one talks about a controller used for 6DOF###

[AMC1280USB](http://motionsim.blogspot.com/p/projects.html)

#####Here's one that's a whole forum of people wanting to build. Good info on motors and shtuff.###

[Motion Forum](http://motionsim.freeforums.net/)

[Motor choosing](http://motionsim.freeforums.net/thread/21/choosing-motors)

## Getting motor angles from leg lengths

Andy has a pretty good function for this, but it makes some assumptions that aren't great. We need to be able to say, for a given leg length on the motion platform, what angle the motor will need to go to. We cannot assume that the motor arm and the connecting rod (going to the platform) are always in-plane. The setup might look something like this:

![motor](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/master/figures/motor_angles.png)

By the way, I (aab) made the above figure in Inkscape, stored it in the figures/ directory of the repository, and then pushed. Now, I can just link to a picture on our own repository instead of using Imgur. Anyway, here's the deal.

* we know that the lengths of the connecting rod and motor are constant
* we can calculate the distance between O and P (the leg lengths from Andy's file)
* we can calculate the position of Q (the connection between the motor arm and the connecting rod) in 3D space for a given angle

Using this, let's find out how to calculate that angle! Given a vector r(p/o), and knowing |r(q/o)| and |r(p/q|, can we find an angle theta between 0 and 90 degrees that satisfies the kinematic chain?

See this for some ideas: [here](https://github.com/ThomasKNR/RotaryStewartPlatform/blob/master/src_arduino_code/platform.ino)

