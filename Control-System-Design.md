#Control System Design

## Rotary Stewart Platform primer

See the notebook (also located in the code repo in the python/ subdirectory) [here](http://nbviewer.jupyter.org/github/Alexanderallenbrown/MotionBase/blob/master/python/RotaryStewartPlatform.ipynb)

## Filter Creation

### High Pass Filters
High pass filters are extremely important to a properly functioning motion simulator. The point of adding high pass filters is evident when one considers the motion of real vehicles and compares this consideration to the possible motion of the simulator. While the motion simulator is capable of motion in six degrees of freedom (surge, sway, heave, roll, pitch, and yaw) just like a real vehicle, however the physical limits on these motions imposed by the design of the simulator mean that it is not capable of perfectly mimicking motion of the vehicle. This means the simulator must use its limited range of motion to trick the user into thinking he or she is in fact experiencing the real deal.

### The Motion Washout Algorithm  
The physical limits of the platform are more imposing in motions directions than in others. Take surge or yaw for example. Both of these motions can theoretically be sustained by a real vehicle for an infinite amount of time. Since The platform cannot surge or yaw infinitely, a different motion must be added in order to simulate this effect. In the case of surge, the platform would be allowed to move forward linearly at the start of the motion, and then pitched backward to maintain the feeling of forward acceleration. While this is happening, the platform would need to recover from the linear motion by translating itself back toward its initial position. This must be done in such a way that it successfully tricks the driver into ignoring this reversing motion, so as to preserve the realism of the simulation. The standard approach to this problem is to employ the Classical Washout Algorithm, which uses high and low pass filters to "washout" the undesirable recovery motions of the simulator.

The first motion the design team decided to tackle was yaw. Yaw is currently being investigated as it is one of the most problematic motions to washout. A real vehicle can yaw infinitely, but the motion simulator is limited to a small angular range. Because of this, a natural starting point was to determine what the actual yaw limit of the platform was. This is currently being done using a MATLAB simulation of the platform motion. Once this limit is known, a good first iteration of the high pass filter for yaw will be developed.

## Physical Limitations of the Platform
Andy and I (Dallis) are currently applying a simple 2D state space vehicle dynamics model to solve for a range of potential yaw rates that could be simulated. Using a statistical distribution of the relevant vehicle parameters Prof Brown pointed us to [here](http://mne.psu.edu/ToBoldlyGo/Publications/Theses/2007_Lapapong_MS.pdf)

Andy and I are exploring yaw rate for various speeds. Using the transfer function of the vehicle motion we are able to see the resulting platform yaw for a sinusoidal vehicle yaw, which was taken to be 5 degrees. 

By adding the high pass filter to this transfer function, we are able to manipulate the filter and observe the changes it has on the platform's motion. 

Dallis and Andy are examining bode plots to find worst case scenario
 
<div style="text-align:center" markdown="1">

![](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/High-Pass-Filter-Creation/figures/delta_to_tilt_commanded.png "Commanded tilt due to x acceleration of the Platform")

Commanded tilt due to x acceleration of the Platform

![](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/High-Pass-Filter-Creation/figures/delta_to_yaw_c.png)

Commanded yaw of the Platform

![](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/High-Pass-Filter-Creation/figures/detla_to_ay_commanded.png)

Commanded ay tilt of the Platform

Sinusoidal delta input of 5sin(wt) will be input, and the motion envelope that results will be examined to see if the platform is capable of the commanded motions. The torque needed to be supplied by the motors to achieve this will also be examined.

![](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/High-Pass-Filter-Creation/figures/Capture.PNG)

Simulink Diagram of current simulation

### Roll Limit Exploration

Andy and I (Dallis) determined the maximum roll angle of the platform given the physical sizes of Mac's CAD design. The angle limit is shown below, along with the angle of each motor arm which would correspond to this motion.

![](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/High-Pass-Filter-Creation/figures/Platform_Roll_error.bmp)

Error in the control arm length vs Platform Roll angle 

![](https://raw.githubusercontent.com/Alexanderallenbrown/MotionBase/High-Pass-Filter-Creation/figures/Roll_angle_plot.bmp)

Roll angle of the Platform vs angle of each motor arm
