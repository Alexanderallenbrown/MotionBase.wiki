##Day One Notes and Discussion##

Some of the first day's discussion revolved around the process of selecting an appropriate motor to use with the motion base. The discussion started with the basic model show below. 

![](http://i.imgur.com/OJsK2h3.png)

A known relationship between torque and angular velocity and acceleration can be derived from this model. This relationship is shown below. 

![](http://mathurl.com/jadoph9.png)

Ti is the input torque (what we are looking for in order to characterize the motor), J is the total angular momentum of the motor and the motion base, and b is the damping of both the motor and the motion base. ![](http://mathurl.com/jv78qec.png) is the angular acceleration, and ![](http://mathurl.com/ht82pkg.png) is the angular velocity. 

One issue surrounding this relationship is that we don't know J. We understand that the biggest factor going into the angular momentum of the system will be the person in the simulator. Knowing this, we can estimate J using a simplified model of a person and assuming the density of the person to be that of water. This estimation, along with angular momentum data from the 3D model of the motion base will be used to calculate the torque needed for the motors. 


##Day Two Notes and Discussions

The day started out with a question about the block diagram in a thesis we were given as a reference. The block diagram in question is shown below. The question asked was in regard to the High and Low Pass filters and why there needs to be these filters in place. In order for the motion simulator to effectively simulate true vehicular motion, what is typically done, physically, is there is an initial jerking motion followed by a slow return to center. This is so the operator feels the initial forces, but does not feel the return ones. This is particularly important for the motion simulator, as it only has a relatively small range of motion. For linear motion, a high pass filter is put in place, and a low pass filter is used for angular motion.

![](http://i.imgur.com/IuyAqw1.png)