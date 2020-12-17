## Listener

To listen for Discord events, DiscordKt leverages the Guava EventBus. To listen to an event, use the `@Subscribe` annotation.
You can annotate *any* function in *any* class that accepts the event you want to listen to.

```kotlin
class MessageLogger {
    @Subscribe
    fun onMessage(event: GuildMessageReceivedEvent) {
        println("ExampleBot :: ${event.message.contentRaw}")
    }
}
```

This function subscribes to the GuildMessageReceivedEvent, which is only one of the events you can listen to. There is a full list of events [here](https://github.com/DV8FromTheWorld/JDA/wiki/8%29-List-of-Events).