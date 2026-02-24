This is a mini Capstone project for my traffic light system.

-----OBEJECTIVES-----
A simple system that allows pedestrians to cross safely and efficiently while keeping traffic flow in unilateral traffic network.

-----COMPONENTS------
1. UV sensor
2. LEDS FOR CARS AND PEDESTRIANS (RED, GREEN AND YELLOW)
3. RESISTORS
4. JUMPER WIRES
5. 2 digits 7-segment display

-----WORKING PRINCIPLE-----
-> The system at its initial state allows cars to pass through (green LED for cars is on) and pedestrians halt
-> The UV detects the proximity of pedestrians
-> Upon detection, it stops detecting for 5 minutes.
-> During this time, the yellow light comes up and a 10 second timer is initialized.
-> On the zero count, cars stop and pedestrians are free to move for 30 seconds before the the car contnues.
-> During the 30 seconds, on the 15th second the yellow LED for car turn on and once that period elapses, the cars continue to move.
-> All these continue in a loop.


-----DATE-----
2-25-2025
