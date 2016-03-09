## Types of Motors ##
There are many different types of motors that offer unique advantages or disadvantages depending on their application. This page will focus on 3 major types of motors: DC, AC, and Servo, listed from least expensive to most expensive. This page will also go through the considerations and concerns of each type of motor as well as the final motor choice for this project. 


###DC###
DC motors are the most basic type of electric motor. A nice explanation of how these motors work can be found here:

[![DC Motor](http://img.youtube.com/vi/LAtPHANEfQo/0.jpg)](http://www.youtube.com/watch?v=LAtPHANEfQo)

Typically, these types of motors are used in low power, low torque applications, and are generally the cheapest option for a motor. Beefier DC motors do exist, but require a lot of power to produce the amount of torque needed for these types of motion simulators. The power supplies and car batteries required to run these DC motors can drive the cost of using these motors very high. Using a DC motor for our application is not the best in terms of cost or torque requirements. 

###AC Induction###
AC motors operate a little differently than DC motors. A quick, but effective explanation of how AC motors work can be found here:

[![AC Motor](https://img.youtube.com/vi/LtJoJBUSe28/0.jpg)](https://www.youtube.com/watch?v=LtJoJBUSe28)

AC motors are relatively inexpensive and robust, leading to widespread use in industry in many applications. One main difference between AC and DC motors is how one controls the speed of the motor. DC motors change speed based on the voltage supplied to it. AC motor speed cannot be controlled this way. Rather, the relative speed of the motor must be changed by changing the frequency of the power supplied to it. In the US, power coming out of the wall has a frequency of 60 Hz. This calls for the need of a variable frequency drive (VFD) that can change the frequency of the power. When choosing an AC motor to use in a motion simulator, a separate VFD is required for each motor. Although this adds cost to the budget, it is still comparable or even cheaper than some of the other options.

###Servo###
Servo motors, both AC and DC, are the most expensive of the three motor options considered. Servo motors differ from the other two in the way that their control system is built in. Servo motors have 3 basic components: a motor, a potentiometer, and a control circuit. As the motor turns, the potentiometer changes resistance, telling the control circuit precisely at what angle the motor shaft is. Servo motors also typically implement proportional control, meaning the speed of the motor's rotation depends on how far away the motor is from the desired position. If the motor has to turn 30 degrees, it will turn faster than if the motor has to turn 5 degrees. As the motor moves, it will slow down as it reaches the desired angle. 

To set a desired angle, a pulse width modulation (PWM) is sent to the servo. 


## Gearboxes ##

### Worm gear vs. Helical gear ###


## Variable Frequency Drives (VFD) ##

[http://www.globalspec.com/reference/59729/203279/chapter-7-speed-control-of-induction-motors](Controlling Induction Motors with VFDs)


## Our selection ##