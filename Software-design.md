##Summary  
  The Motion Base is going to simulate the motion of the car in SpeedDreams. First, car.cpp sends the accelerations and angular velocities to Port 8102 using the UDP protocol.

  In the next step, 
[speed_dreams_platform_thread.py](https://github.com/Alexanderallenbrown/MotionBase/blob/master/mini_platform/python/speed_dreams_platform_thread.py) reads these data from Port 8102. They are filtered using a [motion washout algorithm](https://github.com/Alexanderallenbrown/MotionBase/wiki/Control-System-Design) to simulate vehicle motion.  The algorithm converts accelerations and rotational velocities to desired Motion Base position, x, y, z and roll, pitch, yaw, and then sent to the "master" Arduino. 

  Then, [platform_simple.ino](https://github.com/Alexanderallenbrown/MotionBase/blob/master/mini_platform/platform_simple/platform_simple.ino) uploads to the Mega Arduino, computes the angles required for each of the six motors for the corresponding Motion Base position and sends the angles to their corresponding Arduino. 

  In the last step, [encoder_P_Position.ino](https://github.com/Alexanderallenbrown/MotionBase/blob/master/MotorControl/encoder_P_Position/encoder_P_Position.ino)  controls the angle of each motor. It reads in the motor angle from the encoder, which uses Interrupt Function and is explained below, implements P-D control, and sends command to the VFD. The command includes a voltage input to the direction port, and a voltage input to the drive port.

  To test the codes, a mini-platform which uses six servomotors instead of AC motors is constructed, and there is a difference in step 3 and 4. The difference is described below.  

The software design can be visualized as follows (a less detailed overview can be found on the System Design page):
![](https://github.com/Alexanderallenbrown/MotionBase/blob/master/figures/softwareFlowChart_v2.png)

## PWM Signals
## Arduino Interrupt Function - Explained
Interrupts activate when there is a change in signal A or B from the encoder. When a change is detected, the interrupt function runs once, then the Arduino resumes looping where it left off. B is 90 degrees out of phase so if A just went HIGH and B is HIGH, the motor is spinning forwards; if A just went HIGH and B is LOW the motor is spinning backwards. The encoder count is increased or decreased by one count (according to the change) within the interrupt function. Within the loop the interrupts are turned off, the count is set to the current value, then interrupts are turned back on. This method ensures that the count value being operated on by the loop cannot change mid-loop.

### Adapting Mini-Platform Code to use PWM for Full-size Platform 
The mini-platform uses small hobby-servos which do position control internally. The full-size platform will be doing position control by using a master Arduino which will send PWM signals to individual motor Arduinos, which will in turn send a speed/direction command to the VFD. The master Arduino operates the same as the mini-platform Arduino, but the individual motor Arduinos will have to read a PWM signal and output voltages for speed and direction. The Arduino pulseIn function reads a PWM signal and returns the value in microseconds. In order to convert that value to a useful angle in radians, we use the following equation:
* PWM_us = (motor_zero_position - theta_command)*servo_multiplier