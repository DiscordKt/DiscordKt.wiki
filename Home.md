# DiscordKt

DiscordKt is a Kotlin Discord library, built on top of Kord - a Kotlin Discord API.

### Starting up
The start up procedure for DiscordKt is very simple, you just need to provide the token in order to get going.
```kotlin
fun main(args: Array<String>) {
    val token = "your-bot-token"

    bot(token) {
      prefix { "+" }
    }
}
```
