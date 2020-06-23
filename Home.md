# KUtils (0.15.0)

KUtils is a Kotlin Discord library, allowing you to create Discord bots in Kotlin. It is a wrapper around JDA (Java Discord API), which means it has all of JDA's functionality, plus an additional, powerful suite of tools, functions, and DSLs.

### Starting up
The start up procedure for KUtils is very simple, you just need to provide the token in order to get going.
```kotlin
fun main(args: Array<String>) {
    val token = "your-bot-token"
    startBot(token) {
        configure {
            prefix = "+"
        }
    }
}
```

The `configure` block is a type safe builder for `KConfiguration`. You can find the full documentation for that [here](KConfiguration).