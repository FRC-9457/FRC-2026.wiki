# Description of the problem
the motor will not start even with power, being connected to motor controller with CAN ID 2, (through REV Hardware Client), and being plugged into the computer via USB.
# Expected behavior
The motor should be running with all of these connections, thus when we hit the run button, and use the slider the motor should be running.
<img width="2557"  alt="image" src="https://github.com/user-attachments/assets/9b446ce4-708b-45da-8f32-eab834ef4dd2" />

# Actual behavior
The motor is not moving when we click the run motor button, even with a valid signal (aka solid magenta), yet the code on the spark max is displaying flashing green when we move the slider to the right and flashing red when to the left BUT not moving in any direction, (aka flashing green when going forward and red when in reverse)
https://docs.revrobotics.com/brushless/spark-max/status-led
# How to reproduce 


# Solution
