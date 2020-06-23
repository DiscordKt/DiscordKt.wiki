## Custom Arguments

To make a custom argument, we much extend `ArgumentType`, and implement its abstract methods. Let's take the provided `IntegerArg` definition as our example.

```kotlin
open class IntegerArg(override val name: String = "Integer"): ArgumentType<Int>() {
    companion object : IntegerArg()

    override val consumptionType = ConsumptionType.Single

    override fun convert(arg: String, args: List<String>, event: CommandEvent<*>): ArgumentResult<Int> {
        val int = arg.toIntOrNull() ?: return ArgumentResult.Error("Expected an integer number, got $arg")
        return ArgumentResult.Success(int)
    }

    override fun generateExamples(event: CommandEvent<*>) = mutableListOf(Random.nextInt(0, 100).toString())
}
```

### Class Stub
The class name for every argument should reflect the type of data you're trying to accept, followed by `Arg`. You then extend ArgumentType, providing it the type that you want this argument to produce. Since we want our IntegerArg to produce integers from the string input, we use `ArgumentType<Int>`.

### Parameters
The first parameter in every ArgumentType is the name. This is what the arg will be displayed as in help menus, and in the automatic documentation. You can add any other parameters you think your argument requires.

### Companion Object
The companion object for an ArgumentType is just syntactic sugar for when you're using the argument. This companion object allows you to use an ArgumentType by name instead of having to invoke the constructor. `expect(IntegerArg)` instead of `expect(IntegerArg())`.

### Examples
Examples are used primarily for help menus. When help is invoked on a command, an example from each ArgumentType is selected at random. The `generateExamples` function helps you generate relevant examples on the fly by exposing the CommandEvent.

### ArgumentResult 
Each ArgumentType must return an `ArgumentResult` that matches the type expected by the argument. So in this case, we use `ArgumentResult<Int>` as our return type. The actual return can either be `Success` or `Error`:
- **Error** - The parsing has failed. The input args could not be converted to the required type. The String provided to this function will be sent as a message in the channel where the command was invoked.
- **Success** - The parsing was successful. The input is consumed and the required type is returned.

### Consumption Type
This defines how much input the ArgumentType will potentially consume. These are the options:
- **Single** - The next argument is consumed.
- **Multiple** - Any number of future arguments are consumed.
- **All** - All remaining arguments are consumed.
- **None** - No arguments are consumed.

### Convert
The convert function is the logic behind every ArgumentType. This is what converts the user input into the desired type. It accepts the following:
- **arg: String** - This is the relevant argument passed into the command. As each ArgumentType is processed, args are consumed from the list.
- **args: List<String>** - This list contains all of the remaining arguments passed into a command.
- **event: CommandEvent** - This is the invocation event for the command.
