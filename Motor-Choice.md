## Motor Control Testing ##
The motor was tested for position control using the VFD, encoder, and an Arduino. The result was awesome!
Link to video [here](https://youtu.be/YGP6g-oG4bg).

## Torque-Omega Motor Curve ##
In order to determine motor specifications, it is necessary to calculate potential angular velocity requests from the controller and their corresponding torque requirements. To achieve this, a Matlab simulation was created to process driving data and subsequently calculate torque and angular velocity values. The methods used in the simulation will not be specified on this page. The following Rotary Stewart dimensions were used in plot generation for the image on this page.

    Base radius = 0.402 m

    Platform radius = 0.265 m

    Motor arm length = 0.16 m

    Connecting rod length = 1 m

    Rest height of platform = 1 m

    Mass of platform = 155 kg

    Inertia = 15.63, 35.35, 40.50 kg-m^2

The connecting rods and motor arms were assumed to be massless. The [data file](https://github.com/Alexanderallenbrown/MotionBase/blob/checking-torque-code/motor_torque/2015-01-24_11-49-26.csv) used for the simulation was recorded using inertial measurements from an iPhone mounted in a 2013 Chevrolet Silverado traveling along the on-ramp from route PA-22 to PA-33. The simulation result:

![Torque-Omega](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/Torque-Omega_Curve.png)

At this time, the simulation produces a conservative estimate of the torques required to achieve desired angular velocities because it does not reduce the total torque value to the torque in the direction of the motor shaft. Future revisions of the code will make this reduction. The motor choice must be made based on simulated torque and angular velocity values.

Simulated platform motion:
![platform](https://github.com/Alexanderallenbrown/MotionBase/blob/master/motor_torque/simMotion.gif)

Updated torque-omega curve, less conservative with acceleration and torque scaling:
![t-w](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/filtered t-w graph.png)
![motor bounds](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/motor bounds.png)

## Types of Motors ##
There are many different types of motors that offer unique advantages or disadvantages depending on their application. This page will focus on 3 major types of motors: DC, AC, and Servo, listed from least expensive to most expensive. This page will also go through the considerations and concerns of each type of motor as well as the final motor choice for this project. 


###DC###
DC motors are the most basic type of electric motor. A nice explanation of how these motors work can be found here:

[![DC Motor](http://img.youtube.com/vi/LAtPHANEfQo/0.jpg)](http://www.youtube.com/watch?v=LAtPHANEfQo)

Typically, these types of motors are used in low power, low torque applications, and are generally the cheapest option for a motor. Beefier DC motors do exist, but require a lot of power to produce the amount of torque needed for these types of motion simulators. The power supplies and car batteries required to run these DC motors can drive the cost of using these motors very high. Using a DC motor for our application is not the best in terms of cost or torque requirements. 

###AC Induction###
AC motors operate a little differently than DC motors. A quick, but effective explanation of how AC motors work can be found here:

[![AC Motor](https://img.youtube.com/vi/LtJoJBUSe28/0.jpg)](https://www.youtube.com/watch?v=LtJoJBUSe28)

AC motors are relatively inexpensive and robust, leading to widespread use in industry in many applications. One main difference between AC and DC motors is how one controls the speed of the motor. DC motors change speed based on the voltage supplied to it. AC motor speed cannot be controlled this way. Rather, the relative speed of the motor must be changed by changing the frequency of the power supplied to it. In the US, power coming out of the wall has a frequency of 60 Hz. This calls for the need of a variable frequency drive (VFD) that can change the frequency of the power. When choosing an AC motor to use in a motion simulator, a separate VFD is required for each motor. Although this adds cost to the budget, it is still comparable or even cheaper than some of the other options. Read more about how VFDs work [here](http://machinedesign.com/motorsdrives/abcs-and-1-2-3s-variable-frequency-drives). *While VFDs are capable of running their own PID loops, we chose not to use the built-in PID capability of the VFD so that we had more control over the closed-loop control algorithm.* 

###Servo###
Servo motors, both AC and DC, are the most expensive of the three motor options considered. Servo motors differ from the other two in the way that their control system is built in. Servo motors have 3 basic components: a motor, a potentiometer, and a control circuit. As the motor turns, the potentiometer changes resistance, telling the control circuit precisely at what angle the motor shaft is. Servo motors also typically implement proportional control, meaning the speed of the motor's rotation depends on how far away the motor is from the desired position. If the motor has to turn 30 degrees, it will turn faster than if the motor has to turn 5 degrees. As the motor moves, it will slow down as it reaches the desired angle. 

To set a desired angle, a pulse width modulation (PWM) is sent to the servo. A PMW, as shown below is a signal with a varying duty cycle length. Depending on the length of the duty cycle, the desired angle will change.

![Servo Motor](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/pwm_wave.png)

If a force is placed on the motor trying to move it from the desired angle, the motor will resist it, up to its maximum torque rating. 

The features associated with this type of motor are very desirable for the motion base. However, being the most expensive option, this kind of motor does not fit well in low-budget applications. If one has a large budget, servo motors would be the easiest to implement, as they are not able to be back-driven, up to their torque rating, and they are inherently position controlled based on a single input.

## Gearboxes ##
Gearboxes work in a way that allows one to increase the torque of a motor at the cost of speed. For example, a 50:1 rated gearbox will allow one to increase the torque of the motor 50x while dropping its speed 50x. This is very desirable in the motion base application, as high torques are required to move the base. Gearboxes allow us to select cheaper motors with a high speed and sacrifice some of the unnecessary speed for desired torque.

### Worm gear vs. Helical gear ###
There were two main types of gearboxes considered: Worm gear and Helical gear. Worm gears, as shown below are a special-design gear system that only allow one gear to turn the other gear. Specifically, the design only allows the worm shaft to turn the worm wheel. The worm wheel is unable to to turn the worm shaft. Implemented with the motor, this does not allow the motor to turn if a rotational load is place on the output shaft. This is good for the motion base, as it takes the burden of keeping the mass stationary off of the motor. Using a worm gearbox, a constant torque is not required to keep the motion base from making undesirable movements. This is especially good for safety. If the power cuts out for some reason, the gearbox will take the weight of motion base, and it would not come crashing down. Without the gearbox, a cut in power would result in failure of the motors and the crashing down of the platform.


<img src="https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/Worm_final_drive_.Manual_of_Driving_and_Maintenance.jpg" width="240">


Helical gears are similar to spur gears, but their teeth are cut at angles to each other, as shown below. This allows for a gradual engagement of the teeth. Due to this gradual engagement, these types of gearboxes are quieter and able to carry a higher load than their spur gear counterparts. However, they don't prevent backdrive. Because of this as a safety concern, we will not be using a helical gearbox for our motion base.

![Helical Gear](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/helical_gear.jpg)

## Variable Frequency Drives (VFD) ##

Variable frequency drives, or VFDs are required to control the speed of AC motors. Rather than changing the voltage sent to a DC motor to change the motor's speed, the frequency at which the voltage is sent to the AC motor must be changed. Nominally, a motor plugged into 240V 60Hz plug will spin at a specific speed. However, if the user wants to change speeds, a frequency of 50Hz or 70Hz may be required for the desired speed. A VFD is capable of delivering the motor the proper frequency for a certain speed. If an AC motor is to be used, there is added cost associated with using these motors because of the VFDs required to run them.

## Our selection ##

###Motor###
[Link to Motor](http://www.automationdirect.com/adc/Shopping/Catalog/Motors/AC_Motors_-_General_Purpose_and_Inverter_Duty_(0.25_-_300HP)/AC_Motors-General_Purpose,_Rolled_Steel,_IronHorse_(0.33_-_2HP)/3-Phase_Motors,_56C_(0.33_-_2HP)/MTR-P75-3BD18)

![Motor](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/m_tprs56cmtrs.jpg)

At the suggestion of Thanos, a user on the motion forum, these motors were tested first. Looking at the Torque-Omega Curves and the Data sheet of the motor, it was determined that these motors could provide the right amount of torque at the right amount of rotational speed when used with an 80:1 gearbox.

###Gearbox###
[Link to Gearbox](http://www.automationdirect.com/adc/Shopping/Catalog/Power_Transmission_(Mechanical)/Aluminum_Worm_Gearboxes_(Speed_Reducers)/WGA-50M-080-H1)

![Gearbox](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/m_wga50m080h1.jpg)

This 80:1 gearbox provides the torque needed for the platform, and the motor's maximum rotational speed is more than enough, even with the 80x reduction, for what was simulated.

###VFD###
[Link to VFD](https://www.driveswarehouse.com/p-2525-wj200-007sf.aspx)

<img src="https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/2525_1_.jpg" width = "240">

These VFDs were also at the suggestion of Thanos. They match the motors well, providing the right voltage and frequencies to drive the motors. 
