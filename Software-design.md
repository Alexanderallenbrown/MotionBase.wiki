This is where you will diagram and explain how the source code you develop for the motion base works.

## PWM Signals
## Arduino Interrupt Function in PWM Code - Explained
Interrupts activate when there is a change in signal A or B from the encoder. When a change is detected, the interrupt function runs once, then the Arduino resumes looping where it left off. B is 90 degrees out of phase so if A just went HIGH and B is HIGH, the motor is spinning forwards; if A just went HIGH and B is LOW the motor is spinning backwards. The encoder count is increased or decreased by one count (according to the change) within the interrupt function. Within the loop the interrupts are turned off, the count is set to the current value, then interrupts are turned back on. This method ensures that the count value being operated on by the loop cannot change mid-loop.

### Adapting Mini-Platform Code to use PWM for Full-size Platform 
The mini-platform uses small hobby-servos which do position control internally. The full-size platform will be doing position control by using a master Arduino which will send PWM signals to individual motor Arduinos, which will in turn send an angle command to the VFD. The master Arduino operates the same as the mini-platform Arduino, but the individual motor Arduinos will have to read a PWM signal and output an angle command. The Arduino pulseIn function reads a PWM signal and returns the value in microseconds. In order to convert that value to a useful angle in radians, we use the following equation:
* PWM_us = (motor_zero_position - theta_command)*servo_multiplier
