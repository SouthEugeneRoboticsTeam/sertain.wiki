### What is a subsystem?
When programming robots, it is really important that each functional part of the robot is only given one task at a time. Imagine if you told an arm to move up and to move down at the same time: something unexpected could happen, and in robotics, that's never a good thing. A common way to solve this problem is to divide the robot into *subsystems*. Each subsystem represents a part of the robot that can only preform one task at once.

### How do I create a subsystem?
To create a subsystem, you need to extend the `Subsystem` class. All of the resources pertaining to the subsystem should be contained within the class. Take a look at this example of a subsystem that represents an arm mechanism:
```kotlin
class Arm : Subsystem("Arm") {
	val mc = MotorController(TalonId(0))
}
```
As you can see, the `Arm` class contains a motor controller with is used to move the arm.

### How do I use a subsystem?
To begin using your subsystem, first you need to `add` the subsystem in the main `robot` function. Here's an example of us adding our `Arm` subsystem from earlier:
```kotlin
suspend fun main() = robot {
	add<Arm>()
}
```
Now that your subsystem has been added to sertain, you can `use` it via the `doTask` function. For instance, if we wanted to move the arm at 10% power for 2 seconds:
```kotlin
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
Inside of `doTask`, we are able to call `use` to access our subsystem(s). After using all the needed subsystems, call `action` to set up what the task should do. Notice that `action` takes a lambda which is both a suspend function and extends `CoroutineScope`, meaning that it can be canceled.
### How do I access a subsystem without occupying it?
To access a subsystem, just call `access`.
```kotlin
val arm = access<Arm>()
```
Note that you should not use `access` unless it is absolutely necessary, because if you tell the subsystem to move while a task is running it could cause unexpected behavior.
### Takeaway
Subsystems are very dope and you should use them.