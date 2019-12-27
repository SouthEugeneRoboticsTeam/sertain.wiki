### What is a subsystem?
When programming robots, it is really important that each functional part of the robot is only given one task at a time. A common way to solve this problem is to divide the robot into *subsystems*. Each subsystem represents a part of the robot that can only preform one task at once.

### How do I create a subsystem?
To create a subsystem, you need to extend the `Subsystem` class. All of the resources pertaining to the subsystem should be contained within the class. Here we are creating a subsystem that represents an arm mechanism:
```
class Arm : Subsystem("Arm") {
	val mc = MotorController(TalonId(0))
}
```
As you can see, the `Arm` class contains a motor controller with is used to move the arm.

### How do I use a subsystem?
Using a subsystem? Easy peasy. First ya gotta `add` the subsystem in the main `robot` function. Here's an example of us adding our `Arm` subsystem from earlier:
```
suspend fun main() = robot {
	add<Arm>()
}
```
Now that your subsystem has been added to sertain, you can `use` it via the `doTask` function. For instance, if we wanted to move the arm at 10% power for 2 seconds:
```
doTask("Move Arm") {
	val arm = use<Arm>()
	action {
		onTick {
			arm.mc.setPercentOutput(0.1)
		}
		delay(2000)
		cancel()
	}
}
```
Inside of `doTask`, we are able to call `use` to access our subsystem(s). After using all the needed subsystems, call `action` to set up what the task should be. In this case, we set the percent output of the arm to be 10% for 2 seconds and then cancel the command. The reason that we need to use `doTask` to give our subsystem a task is because it is important that subsystems only do one task at a time. If `doTask` is called on a subsystem when that subsystem is already in use, then the new command will cancel and replace the old one.

### Takeaway
Subsystems are very dope and you should use them.