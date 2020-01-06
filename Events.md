### What are events?
Usually in object oriented programming, listening for events involves extending a class and overriding functions. However, this approach is very verbose and not very flexible. Introducing events: with events you can subscribe to any event anywhere, and you can cancel your subscription any time you like. When the event that you subscribe to is fired, the lambda passed into the subscribe function will be called.

### How can I subscribe to an event?
To subscribe to an event, you must be inside a `CoroutineScope`. The `subscribe` function launches a new coroutine that will launch a coroutines running the assigned code. Take a look at this:
```kotlin
subscribe<Enable> {
	println("Enabled!")
}
```
This code creates a subscriber to the enable event, which will print `"Enabled!"` whenever `Enable` is fired. Note that `subscribe` calls `launch`, so a new coroutine is created and the code does not suspend. The function returns the `Job` that is returned by `launch`, so you can call `join` and `cancel` and any other function owned by `Job`. This example shows an event subscriber that is joined to the parent coroutine.
```kotlin
subscribe<Enabled> {
	println("Enabled!")
}.join()
```

### How do I create my own events?
Creating your own events can sometimes be useful, and sertain gives you this capability. To create an event, just make a class that implements `Event`.
```kotlin
class ArmShouldMove : Event
```
You can then fire the event using fire:
```kotlin
fire(ArmShouldMove())
```