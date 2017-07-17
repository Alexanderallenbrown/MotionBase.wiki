# Work Journal

## May 17, 2017
___
12:00pm
aab working.

* re-soldered broken panel pot (for motor 3) and fixed some of the pins in the 9-pin connector, which were not correctly seated. 
* mounted one switch and pot for motor 3 to panel for testing. 
* fused basic_speeddirectioncontrol.ino with raised platform code. Now has jog mode AND open loop mode, but they are not yet controlled by switches. Called new arduino file 2017_05_17_motorcontrol.ino. Not pushed to repo yet.
* WORKS! I think the problems we had with the encoder the other day were either due to a bad connection on the potentiometer causing noise, or the header pins connecting JF's shield to the Arduino were not actually in the sockets. These stackable headers are shit.
* NOTE: We need to order more potentiometers.... :(
12:55 out.

## June 5, 2017
___
11:00 am

* New wire headers installed.
* Servo signal cables headed and installed.
* Going to start installing remaining potentiometers and switches.
* Emergency stop may not be the setup we'd want to keep forever. (a few loose wires stretch across the box)
* Additional reattaching will be needed from the e-stop cables, specifically the soldering of those red wires to voltage sources (a few wires may need reattaching to various VFD's back ports)

___

## June 6, 2017

___
3pm (after sam left)

JF and AB working:

Testing wiring on new panel:

All motors passed VFD cutoff switch test. All arduinos programmed with June 6 arduino code.

* M6 all jog mode functions tested and passed
* M5 direction and/or zero position wrong? 
* M4 all jog mode functions tested and passed
* M3 all jog mode functions tested and passed. THIS MOTOR IS WAY FASTER THAN OTHERS. Copy settings for others?
* M2 all jog mode functions tested and passed.
* M1 all jog mode functions tested and passed.


## June 8, 2017
___
9:00 am

* Paths to Remember:
* Blender Simulation: /brownlab/motionbase/OSVR-Blender/Examples/flat_straight_road_two_lanes_2.blend
* To start VR headset: sudo osvr_server osvr_server_config.VideoBasedHMDTrackerAllParams.sample.json 
* Path to open input thread: /brownlab/motionbase/mini_platform/python/speed_dreams_platform_threads.py
* Python File run in blender to output to thread: /brownlab/motionbase/OSVR-Blender/Examples/pythonmotionbase.py

## June 15, 2017
___
8:00 am

* USB of Deer information put onto main computer
* Stored in:
* /brownlab/motionbase/OSVR-Blender/deer_evasion
* Deer inserted into straight road, can be controlled by arrow keys
* Armature and model attached

## June 21, 2017
___
10:00 am

* Tasks for today:
* Skin Deer in Straight Road
* Train PoleCart.py
* Determine Quick Way to Run many trials

## June 26, 2017
___
10:00 am

* Straight track can now loop indefinitely
* At every replacing to the beginning of the track, a deer will spawn in a new portion of the track
* Deer randomly placed at any distance, and 50/50% chance on each side of the road
* When the car approaches the deer close enough, the deer will begin moving across the road at constant speed.

Next Steps:
* Manage some recording of data
* The actual determination of better movement. This constant velocity cross is just a place holder.

____
## July 10, 2017

**AAB**

* http://workbench.lafayette.edu/~brownaa/tire_animation.html see this for how the Pacejka works.
* here is the Pacejka tire model in javascript: https://gist.github.com/Alexanderallenbrown/ad93dd59fd72ad1b45dab7d1dad857a5
* Sam goals for monday
   * Autonomous car for testing
   * rest of deer params implemented (cone $\sigma$, deer max speed, deer first order response)

**SLC**

* Autonomous Model Done, seeks the center of the road


## July 11, 2017

* Remainder of deer variables implemented

*Future Stuff:
- Cap limits of turning distribution
- Force FeedBack on Wheel
- Stationary Deer in addition to moving ones
- Output deer information to many separate files
- Figure out motion base stuff

## July 13, 2017

* Fixed the force feedback (event3 selected, instead of event11)
Now Force FeedBack is related to slip angle in car(object of type DugoffBicycleModel)
In DugWrap, every instance, alpha_f(slip angle) is taken from car, and if less than 3 degrees, force feedback is at max(100). Greater than 3, force feedback decreases to 20 at 9 degrees.
* Future Tasks:
--Tie autonomous driving to buttons on the steering wheel

## July 17, 2017

* Textured Road 
* Scaled Road
* Deer Dimensions: (Will Be applied to deer)
http://www.esf.edu/aec/adks/mammals/wtd.htm