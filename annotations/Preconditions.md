## Preconditions

Preconditions are a way to validate the state of things before you begin to process a command.  You have access to the CommandEvent, from which you can access who invoked the command, where it was invoked, etc.

```kotlin
@Precondition
fun nameBeginsWithF() = precondition {
    if(it.author.name.toLowerCase().startsWith("F")) {
        return@precondition Pass
    } else {
        return@precondition Fail("Your name must start with F!")
    }
}
```

Above, is an example usage. This checks if the CommandEvent author's name starts 
with an F. If it does, they will pass this precondition. All preconditions must be passed in order for a command to be run.

If the precondition is failed, the String passed into `Fail` will be produced as a message in the channel where the command was attempted.