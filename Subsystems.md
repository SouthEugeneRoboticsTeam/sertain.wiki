### What is a subsystem?
When programming robots, it is really important that each functional part of the robot is only given one task at a time. A common way to solve this problem is to divide the robot into *subsystems*. Each subsystem represents a part of the robot that can only preform one task at once.

### how do I create a subsystem
To create a subsystem, you need to extend the `Subsystem` class. Here we are creating a subsystem that represents an arm mechanism.
```
class Arm : Subsystem("Arm") {
	val motor controller = MotorController(TalonId(0))
}
```
As you can see, the `Arm` class contains all the important resources regarding the control of the arm.