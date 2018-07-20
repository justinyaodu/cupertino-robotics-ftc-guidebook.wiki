**This page is currently in progress.**

# Controlling Motors in Tele-Op
## What are Motors?
Motors are used on a robot when an axle needs to be turned with power and less precision. 
## Uses in Tele-Op
In Tele-Op they are most commonly used to drive the robot around. They are also used in pulley systems. 
## Types Of Motor
In our robotics program, there are three types of motors: AndyMark motor, REV Robotics Core Hex Motors, and REV Robotics HD Hex Motors.
## Coding the motor to move.
The code for moving a motor in teleOp is very simple.
1. To begin, import the motor class at the start of the code.
2. Then declare the motor attribute in the class.
3. Next, tell the expansion hub to find the motor in the initialization method.
4. Finally, tell the motor to move.
## Functions Used
1. `import com.qualcomm.robotcore.hardware.DcMotor;`
2. `motorName = hardwareMap.dcMotor.get("motor");``//One can replace motor as long as it matches with the name on the phone. This Function finds the motor in the initialization method.`
3. `motorName.setPower(1); // motorName must be the same as the declared motor name, This moves the motor.`
4. `motor.setDirection(DcMotorSimple.Direction.REVERSE);// reverse's the direction of one of the motors`
# Quiz
[Quiz for Motors in Tele-Op](https://goo.gl/forms/CDHuX9Orpa5aJhFp1)
 

