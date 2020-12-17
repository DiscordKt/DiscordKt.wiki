## Commands

To register commands using DiscordKt, start by using the `@CommandSet` annotation. This annotation has one property,
`category`, which is a string that represents the category name. Here is an example CommandSet.

```kotlin
@CommandSet("Utility")
fun utilityCommands() = commands {
    command("Ping") {
        description = "Responds with pong!"
        execute {
            it.respond("pong!")
        }
    }
}
```

This creates a category with the name `Utility` and a single command named `Ping`. This command is also provided a description, which will be visible whenever someone invokes `help` on the command, as well as written into the automatic documentation.

### Invoking Commands
Assuming that your bot is configured with the prefix `+`, you can now invoke your command with `++ping`. This will trigger the `execute` function, which is the action block of all commands.

### Commands with Arguments
The command above is nice, but it's very limited in what it can do. Most of the time, you'll want your commands to accept some input from the user. For this, you can see the [Using Arguments](arguments/Using-Arguments) page.
