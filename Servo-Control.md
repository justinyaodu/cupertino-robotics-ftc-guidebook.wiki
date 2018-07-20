**This page is currently in progress.**

# Servo Control

##What are Servos?
Servos are used to rotate objects more precisely but with less power. They can either rotate a certain amount (180 degrees maximum) or be set to continuously rotate. In Cupertino High School Robotics (FTC Division), we use both Andy Mark ○r “Hi-Tec” Servos and REV Robotics “Smart Robot” Servos.

## Uses in FTC
Can Someone please fill this section out.

## Types of Servos
In our robotics Program there are two Servos we use primarily: AndyMark or Hi-Tec Servos and REV Robotics "Smart Robot Servos"

## Coding the Servos
1. Import the Servo class at the top of the code
2. Declare the Servo attribute in the class
3. Next, tell the expansion hub to find the servo in the initialization method.
4. Finally tell the servo to turn.

## Functions used

`// most of the functions used in coding the servo
    are similar to the motor functions replacing 
    Motor with Servo`
1. `import com.qualcomm.robotcore.hardware.Servo;`
2. `private Servo leftServo;`
3. `leftServo = hardwareMap.servo.get("leftServo");`


