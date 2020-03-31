### Setting up
To set up robot program, start by using the robot function. The function takes a lambda, which should serve as the entry point of the robot program. For example:
```kotlin
suspend fun main() = robot {
  // Your code goes here
}
```

### Subscribing to robot events
There are event subscribers for all the critical robot events that can occur while the robot is activated. These events include `Enable`, `Disable`, `Teleop`, `Auto`, and `Test`. Look at this:
```kotlin
suspend fun main() = robot {
    onEnable {
        // enable code goes here.
    }
}
```
Here, we subscribe to the `Enable` event using the `onEnable` event subscriber. Note that whatever code you assign to the subscriber will continue, even if the robot switches into a different mode. The entry below describes how to solve this. 

### Subscribing between robot events
There is also a way to have your code automatically cancel when the robot goes into a different mode. For instance:
```kotlin
suspend fun main() = robot {
    whileTeleop {
        // teleop code goes here.
    }
}
```
In this example, `whileAuto` runs the  code when `Teleop` is fired and cancels it when `Disable`, `Auto` or `Test` is fired.