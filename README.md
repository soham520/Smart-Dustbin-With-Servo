# SMART DUSTBIN WITH SERVO

## CODTECH Internship Project

**Intern ID:** CIS1273  
**Full Name:** Soham Ravindra Mane  
**No. of Weeks:** 4 Weeks  
**Project Name:** Smart Dustbin With Servo

## Project Scope
This project is an automatic smart dustbin using Arduino Uno, an ultrasonic sensor (HC-SR04), and a servo motor.

The ultrasonic sensor detects an object near the dustbin. When an object is detected within 20 cm, the servo motor automatically opens the dustbin lid. After 3 seconds, the lid closes automatically.

## Components Used
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- Servo Motor
- Jumper Wires

## Working Principle
1. Ultrasonic sensor detects nearby objects.
2. Arduino measures the distance.
3. If the distance is less than 20 cm, the servo rotates to 90 degrees.
4. The dustbin lid opens.
5. After 3 seconds, the servo returns to 0 degrees.

## Source Code
The Arduino source code is available in `sketch.ino`.

## Screenshots

### Dustbin Closed
![Dustbin Closed](Dustbin_Closed.png)

### Dustbin Open
![Dustbin Open](Dustbin_Open.png)

## Simulation
The project was designed and tested using Wokwi Simulator.

## Conclusion
This project demonstrates an automatic dustbin system that reduces the need for manual contact and promotes better hygiene.

**Submitted as part of CODTECH Internship.**
