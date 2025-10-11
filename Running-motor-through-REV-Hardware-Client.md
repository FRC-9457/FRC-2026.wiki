# Description of the problem
the motor will not start even with power, being connected to motor controller with CAN ID 2, (through REV Hardware Client), and being plugged into the computer via USB.
# Expected behavior
The motor should be running with all of these connections, thus when we hit the run button, and use the slider the motor should be running.
<img width="2557"  alt="image" src="https://github.com/user-attachments/assets/9b446ce4-708b-45da-8f32-eab834ef4dd2" />

# Actual behavior
The motor is not moving when we click the run motor button, even with a valid signal (aka solid magenta), yet the code on the spark max is displaying flashing green when we move the slider to the right and flashing red when to the left BUT not moving in any direction, (aka flashing green when going forward and red when in reverse)
<img width="990"  alt="image" src="https://github.com/user-attachments/assets/f5912e31-62c3-4da0-b331-80ded765918c" />

https://docs.revrobotics.com/brushless/spark-max/status-led
# How to reproduce 
Using a testbed NOT a robot
# Notes
## Attempt 1
- https://docs.revrobotics.com/brushless/spark-max/troubleshooting
<img width="1223"  alt="image" src="https://github.com/user-attachments/assets/44d0937c-ad90-445c-9d58-ddef608e9f15" />

- Disconnected Can wires, turned off PDH, disconnected motor controller from computer, reconnected the motor controller to the computer and turned on the PDH again, yet it still did not work.

## Attempt 2

- same link as Attempt 1
<img width="1224"  alt="image" src="https://github.com/user-attachments/assets/eccc7a18-e8b1-4a0a-a0d7-deccf410c18f" />

- cleared sticky faults but the motor was still not running.

- sticky faults
<img width="2559"  alt="image" src="https://github.com/user-attachments/assets/1c383d31-0474-4ef0-8f1c-276604f49bf4" />

## Attempt 3

- pulled the fuse and checked conductivity

# Solution
swap out the motor controller

Or, restart computer