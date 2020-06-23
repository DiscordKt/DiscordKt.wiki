## Optional Arguments

If you want to allow the user to omit certain input from a command, you can make the argument optional.

```kotlin
command("DisplayText") {
    description = "Display some text."
    execute(WordArg.makeOptional("Hello")) {
        val text = it.args.first
        it.respond("Your text is: $text")
    }
}
```

This command will accept a `WordArg`, but also makes it optional. You can now invoke `DisplayText` with a single word, or without any arguments at all. 

To set this up, we call `makeOptional` on the `ArgumentType` that we want to allow. We then provide a default value as a fallback if none is provided by the user. This default value is also type-safe, meaning that the type of default must match the output of the ArgumentType. You cannot provide a String default to an IntegerArg, for example.

In this case, when called with no arguments, the value of the text is `"Hello"`.